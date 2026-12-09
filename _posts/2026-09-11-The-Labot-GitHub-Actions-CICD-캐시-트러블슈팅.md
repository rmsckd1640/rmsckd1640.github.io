---
title: "[The Labot] GitHub Actions CI/CD 캐시 트러블슈팅"
date: 2026-09-11 01:48:49 +0900
tags: ["트러블슈팅"]
thumbnail: /assets/img/thumbs/the-labot.png
summary: "GitHub Actions CI/CD에 넣은 캐시가 의도대로 동작하지 않던 원인을 실행 로그로 찾고, CD는 캐시를 빼고 CI는 저장 트리거를 넣어 빌드 시간을 줄였다."
---

> 건설 현장 근로자 투입부터 정산까지 노무관리를 한 곳에서 처리하는 서비스 [The Labot](https://github.com/The-Labot)의 CI/CD에서, 캐시가 의도대로 동작하지 않던 원인을 찾고 고친 과정을 정리한 글입니다.

## 1. 문제 상황

The Labot 프로젝트에서 GitHub Actions로 CI/CD를 구축했다. PR을 올리면 CI가 빌드를 검증하고, main에 머지되면 CD가 Docker 이미지를 만들어 Docker Hub에 올린 뒤 EC2에서 내려받아 실행하는 구조다.

![](/assets/img/posts/labot-cicd-cache/01.png)

CI/CD를 구성하면서 빌드 시간을 줄이기 위해 양쪽에 캐시를 적용했다.

- CI: Gradle 의존성 캐시 (`setup-gradle`)
- CD: Docker 레이어 캐시 (`cache-from/to: type=gha`)

그러나 프로젝트를 다시 살펴보면서 실행 이력을 열어보니 두 캐시 모두 의도대로 동작하지 않고 있었다.

## 2. 원인 분석 및 해결

### 2.1 CD

CD에서 이미지를 빌드해 Docker Hub에 올리는 `build-and-push` job의 소요 시간을 확인해보니 대부분의 배포가 106초 안팎에 머물러 있었다.

그중 눈에 띄는 예외가 하나 있었는데, docker-compose 설정만 바꾸고 Java 파일은 한 줄도 건드리지 않은 커밋이었다. 그 배포만 18초 만에 끝났다.

![](/assets/img/posts/labot-cicd-cache/02.png)

![](/assets/img/posts/labot-cicd-cache/03.png)

원인을 찾으려고 Dockerfile을 열어봤다. 프로젝트 전체를 하나의 레이어로 복사한 뒤 의존성 다운로드와 컴파일을 한 번에 수행하고 있었다.

```dockerfile
FROM gradle:8.14.3-jdk21 AS builder
WORKDIR /app
COPY . .                          # 프로젝트 전체를 한 번에 복사
RUN gradle bootJar --no-daemon    # 의존성 다운로드 + 컴파일
```

Docker 레이어 캐시의 판정 규칙은 두 가지다.

> 1. `COPY`는 복사 대상의 변경 여부를 기준으로 캐시 적중 여부를 판단한다.
>
> 2. 한 레이어가 미스되면 그 이후 레이어는 캐시를 사용할 수 없다.

소스 코드 한 줄만 수정해도 `COPY . .`가 미스되고, 이후의 `RUN gradle bootJar`까지 다시 실행되는 구조였다.

앞서 빠르게 끝난 배포는 Java 파일을 건드리지 않아 `COPY . .`가 적중했고, 그래서 그 아래까지 전부 재사용된 경우였다. 결국 Java 소스가 바뀌는 순간 캐시가 무력해지는 구조였다.

로컬에서 동일한 상황을 재현해봤다.

```
#9  [builder 3/4] COPY . .
#9  DONE 0.1s                           <- 소스가 바뀌어 캐시 미스
#10 [builder 4/4] RUN gradle bootJar --no-daemon
#10 DONE 48.2s                          <- 위가 미스라 통째로 재실행
```

`COPY` 자체는 0.1초로 빠르다. 문제는 이 레이어가 미스되면서 아래의 `RUN`까지 재실행을 강제한다는 점이었다. 그 48.2초 안에는 매번 의존성 다운로드가 포함되어 있었다.

#### 해결 1 — 레이어 분리

`RUN gradle bootJar` 안에는 성격이 다른 두 작업이 있다. 의존성 다운로드는 `build.gradle`만 보고 하는 일이고, 컴파일은 자바 코드를 보고 하는 일이다.

자바를 고쳤으니 컴파일을 다시 하는 건 당연하지만, 의존성 다운로드까지 딸려 갈 이유는 없었다.

따라서 의존성 다운로드와 소스 컴파일을 별도 레이어로 분리했다. 의존성 관련 파일만 먼저 복사해 의존성을 다운로드하고, 이후 소스 코드를 복사해 컴파일하도록 바꿨다.

```dockerfile
FROM gradle:8.14.3-jdk21 AS deps
WORKDIR /app
COPY build.gradle settings.gradle ./
RUN gradle dependencies --no-daemon     # build.gradle이 바뀔 때만 재실행

FROM deps AS builder
COPY src ./src
RUN gradle bootJar --no-daemon          # 소스 변경 시 컴파일만
```

수정 후 로컬에서 자바 소스만 변경해 다시 빌드해보니 의존성 다운로드 단계는 캐시가 적중하고, 컴파일만 다시 실행됐다.

```
#10 [deps 4/4] RUN gradle dependencies --no-daemon
#10 CACHED                                          <- 소스가 바뀌어도 재사용
#12 [builder 2/2] RUN gradle bootJar --no-daemon
#12 DONE 21.2s                                      <- 컴파일만
```

그 결과 로컬 빌드 시간은 52초에서 24초로 줄었다.

그런데 머지 후 `build-and-push`를 확인해보니 113초가 걸렸다. 로컬에서는 빌드 시간이 절반 이하로 줄었지만, CD에서는 기대한 만큼의 효과가 나타나지 않았다.

원인을 확인하기 위해 러너에서 각 스텝이 실제로 얼마나 걸리는지 분해해봤다.

```
#13 [deps 4/4] RUN gradle dependencies --no-daemon
#13 CACHED                              <- 적중했지만
#13 DONE 19.4s                          <- 레이어를 내려받느라 19.4초

#14 [builder 1/2] COPY src ./src
#14 DONE 2.0s

#15 [builder 2/2] RUN gradle bootJar --no-daemon
#15 DONE 28.0s                          <- 컴파일만

#18 exporting to image
#18 DONE 8.6s

#20 exporting to GitHub Actions Cache
#20 DONE 33.3s                          <- 캐시 업로드
```

`CACHED`가 찍혀도 공짜가 아니었다. 러너의 캐시는 GitHub의 외부 저장소에 있으므로, 적중한다는 건 그 레이어를 네트워크로 내려받는다는 뜻이다. 게다가 빌드가 끝나면 다시 업로드한다. 의존성 레이어는 수백 MB라 왕복 비용이 컸다.

> 캐시가 절약하는 것 — 캐시 없이 러너에서 받는 Gradle 의존성 다운로드 24.5초
>
> 캐시 비용 — 다운로드 19.4초 + 업로드 33.3초 = 52.7초

러너는 Maven Central과의 회선이 빨라 의존성을 직접 받아도 24.5초면 끝난다. 캐시에서 받는 19.4초와 큰 차이가 없으니 실질 절약은 5초 남짓이고, 거기에 업로드 비용이 매번 붙는 구조였다.

로컬에서는 캐시가 디스크에 있어 복원 비용이 거의 없었고, 의존성 다운로드 자체가 병목이었기 때문에 캐시 효과가 컸다.

결국 로컬에서 확인한 개선 효과를 실행 환경이 다른 CD에도 그대로 적용한 것이 판단 오류였다.

#### 해결 2 — 캐시 제거

`cd.yml`에서 캐시 두 줄을 제거했다.

캐시를 사용하면 캐시 다운로드와 업로드에 각각 시간이 발생했고, 실제로 캐시로 절약하는 시간보다 캐시를 주고받는 비용이 더 컸다.

캐시를 제거하면 다운로드 19.4초와 업로드 33.3초가 사라지고 대신 의존성 다운로드 24.5초가 들어오므로, 113초에서 약 85초로 줄어들 것으로 예상했다.

![](/assets/img/posts/labot-cicd-cache/04.png)

> 머지 후 실측 87초로 예상과 거의 일치했다. 이후 배포는 77\~82초로 안정됐다.

레이어 분리는 유지했다. CD에서는 캐시를 제거했기 때문에 레이어 분리의 효과는 없지만, 로컬에서는 의존성 레이어를 재사용할 수 있어 반복 빌드 시간을 줄일 수 있다.

### 2.2 CI

CI 로그를 확인해보니 PR을 실행할 때마다 Gradle 캐시가 없는 상태로 시작하고 있었다.

```text
cache-read-only: true
Gradle User Home cache not found. Will initialize empty.
```

원인을 확인해보니 내가 구현한 CI는 머지 전 검증이 목적이라 `pull_request`에서만 실행하고 있었다.

```yaml
on:
  pull_request:
    branches: [main]
```

`setup-gradle`은 기본 브랜치에서 실행될 때 캐시를 저장하고, 그 외 브랜치에서는 읽기 전용으로 동작한다. GitHub Actions 캐시는 브랜치 범위를 가지기 때문에, 기본 브랜치에서 만든 캐시를 다른 브랜치에서 읽을 수 있다.

하지만 `main`에서 캐시를 저장하는 실행 자체가 없었기 때문에 캐시는 계속 비어 있었고, PR마다 의존성을 새로 받고 있었다.

따라서 `main`에 머지될 때도 CI가 실행되도록 `push` 트리거를 추가했다.

```yaml
on:
  pull_request:
    branches: [main]
  push:
    branches: [main]
```

코드 변경에 따라 컴파일 시간이 달라질 수 있기 때문에, 같은 PR의 실행 결과를 기준으로 캐시가 없을 때와 적중했을 때를 비교했다.

| 실행             | `gradle caching` | `gradle build` | `Post gradle caching` |  합계 |
| -------------- | ---------------: | -------------: | --------------------: | --: |
| 캐시 미적중 (PR)    |               1초 |            71초 |                    0초 | 72초 |
| 캐시 저장 (main)   |               2초 |            66초 |                   23초 | 91초 |
| 캐시 적중 (PR 재실행) |               6초 |            34초 |                    1초 | 41초 |

캐시 적중으로 의존성을 재사용하면서 `gradle build`가 71초에서 34초로 줄었다. 캐시를 내려받는 데 5초가 추가로 들었지만 절약분이 훨씬 컸다. 저장에 걸린 23초는 `main` 실행에서 한 번 발생하고, 이후 PR들이 그 캐시를 재사용한다.

> 캐시 적중 후 `gradle` 관련 스텝 72초 → 41초

## 3. 결과 및 회고

| 항목 | 개선 전 | 개선 후 | 단축 | 개선 방법 |
|---|---:|---:|---:|---|
| CD `build-and-push` | 106초 | 87초 | 19초 (18%) | 레이어 분리 + Docker 캐시 제거 |
| CI gradle 관련 스텝 | 72초 | 41초 | 31초 (43%) | main push 트리거 추가 |
| 로컬 빌드 | 52초 | 24초 | 28초 (54%) | Docker 레이어 분리 |

두 캐시 모두 설정 자체에는 문제가 없었다. 문법도 맞고 오류도 없었고 워크플로는 초록불로 끝났다. 무력했던 이유는 각각 달랐는데, CD는 Dockerfile 구조 때문이었고 CI는 트리거 구조 때문이었다. 둘 다 실행 로그를 열어봐야 보이는 종류였다.

결론도 정반대로 났다. 같은 GitHub Actions 캐시인데 CD는 빼는 것이, CI는 넣는 것이 이득이었다. 캐시가 아끼는 시간과 캐시를 주고받는 비용 중 어느 쪽이 큰지가 경우마다 달랐기 때문이다. 로컬에서 빌드를 절반 아래로 줄여준 레이어 분리도 정작 CD에서는 전체 배포 시간을 줄이는 효과로 이어지지 않았다.

앞으로는 설정을 넣는 것으로 끝내지 않고, 그 환경에서 실제로 이득인지 숫자로 확인해야겠다.
