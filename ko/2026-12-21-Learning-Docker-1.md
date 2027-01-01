---
layout: post
date: 2026-12-23
series: Docker를 알아보자
tags:
  - Docker
  - container
title: "Docker를 알아보자 1편: Docker란?"
description: "컨테이너와 VM의 차이, 이미지와 레지스트리, Docker 데몬의 작동 방식을 정리했습니다. 이미지를 빌드하고 공유하고 실행하는 기본 명령어도 담았습니다."
lang: ko
---
# 들어가며
Docker는 새 프로젝트를 시작할 때 자주 찾게 되는 유용한 기술 중 하나입니다. 그런데 Docker로 새 프로젝트를 시작할 때마다 컨테이너가 어떻게 동작하는지, 이미지 태그는 어떻게 동작하는지, 이런 저런 용어가 무슨 뜻이었는지 같은 걸 매번 똑같이 구글링하게 되는 것 같습니다. 그래서 시간을 내서 제가 공부하고 이해한 컨테이너 및 Docker 관련 개념과 내용을 정리를 해보고 싶었습니다.

이 글은 제가 지금까지 이해한 내용을 바탕으로 Docker와 컨테이너 기술의 핵심 개념과 큰 그림을 정리한 글입니다.

# 컨테이너란?
## 소프트웨어를 위한 화물 컨테이너
![realContainers](_posts/images/realContainers.png)

컨테이너라는 이름은 화물 컨테이너에서 따왔는데, 꽤 잘 들어맞는 비유인 것 같습니다. 표준 화물 컨테이너가 나오기 전에는 모양도 크기도 제각각인 화물들을 서로 어떤 영향을 미칠지 고려하며 하나씩 배에 실어야 했습니다. 모든 화물을 표준 크기의 박스에 담게 되면서 배나 트럭 같은 운송수단은 더 이상 안에 뭐가 들었는지 신경 쓸 필요가 없어졌습니다. 보이는 박스를 어떻게 다루고 운반할지만 알면 되니까요.

소프트웨어의 컨테이너도 똑같은 일을 합니다. 애플리케이션을 실행에 필요한 모든 것(런타임, 라이브러리, 설정 파일)과 함께 박스에 담아 두면, 컨테이너를 실행할 수 있는 컴퓨터는 어디서든 그 박스를 똑같이 실행할 수 있습니다.
![dockerSameContainerEverywhere](_posts/images/dockerSameContainerEverywhere.png)

자주 볼 수 있는 "제 컴퓨터에서는 되는데요?" 문제를 컨테이너도 비슷하게 해결합니다. 컨테이너가 자기 환경을 통째로 들고 다니기 때문에, 운영 서버나 제 노트북에 어떤 라이브러리가 설치되어 있는지는 상관이 없습니다. 개발, 테스트, 운영 환경에서 모두 같은 컨테이너가 돌아갑니다.

## 컨테이너는 그냥 프로세스다
컨테이너는 작은 VM이 아닙니다. 자체 운영체제도, 자체 커널도 없습니다. 간단히 말하면 호스트에서 돌아가는 평범한 프로세스인데, Linux 커널이 이 프로세스를 격리해서 시스템 전체에 자기 혼자만 있는 것처럼 보이게 해 줍니다. 컨테이너 안에서는 자기만의 파일 시스템, 네트워크, 프로세스 트리가 보이지만, 실제로는 다른 모든 프로세스와 호스트의 커널을 같이 쓰고 있습니다.

커널은 자체 기능 몇 가지 (namespace, cgroup, OverlayFS)로 이걸 해냅니다.

## 컨테이너 vs. VM
![containersVsVM](_posts/images/containersVsVM.webp)
(이미지 출처 : Kubernetes in Action, 2nd Edition, Manning)

VM도 애플리케이션을 격리하는 방법입니다. 하이퍼바이저가 하드웨어 리소스를 여러 VM에 나눠 주고, 각 VM은 자체 커널이 있는 게스트 OS를 따로 돌립니다. (하이퍼바이저에는 두 종류가 있습니다. Type 1은 Proxmox처럼 하드웨어 위에서 바로 돌아가고, Type 2는 VirtualBox처럼 호스트 OS 위에서 돌아갑니다.)

컨테이너는 VM과 몇 가지가 다릅니다:
- 오버헤드: VM은 애플리케이션 말고도 OS 전체와 그 시스템 프로세스를 VM마다 돌립니다. 컨테이너는 호스트에 프로세스가 하나 더 생기는 것뿐이라 중복되는 시스템 프로세스가 없습니다. 그래서 같은 컴퓨터에 VM보다 훨씬 많은 컨테이너를 띄울 수 있습니다.
- 시작 시간: VM을 시작하려면 OS를 부팅해야 합니다. 컨테이너는 프로세스 하나만 시작하면 되니 훨씬 빠릅니다.
- 격리: 격리 수준은 VM이 더 높습니다. VM마다 자체 커널이 있고, 하이퍼바이저가 VM들을 하드웨어 수준에서 분리합니다. 컨테이너는 모두 호스트의 커널을 공유하기 때문에, 커널 버그나 잘못된 설정 하나가 호스트의 모든 컨테이너에 영향을 줄 수 있습니다.
- 메모리: VM은 각자 자기 몫의 메모리를 할당받고, 컨테이너는 (따로 제한을 걸지 않는 한) 호스트의 메모리를 같이 씁니다.

### 어디서든 돌아간다...?
그런데 "어디서든 돌아간다"는 말도 완전히 맞는 말은 아닙니다. 컨테이너는 호스트의 커널을 공유하기 때문에 몇 가지 한계가 있습니다:
- 커널: 앱에 특정 커널 버전이나 커널 모듈이 필요한데 호스트에 그게 없으면 돌아가지 않습니다.
- CPU 아키텍처: x86(amd64)용으로 빌드한 이미지는 Docker가 설치되어 있다고 해서 ARM 컴퓨터(arm64)에서 돌아가지는 않습니다. 해당 아키텍처용으로 빌드해야 합니다. 다행히 Docker Hub에는 멀티 아키텍처 이미지가 많아서, Docker가 알아서 맞는 이미지를 가져옵니다. 그렇지 않으면 에뮬레이션이나 VM이 필요합니다.
- 운영체제: Linux 컨테이너에는 Linux 커널이 필요합니다. 재미있는 사실은, Windows와 macOS에서는 Docker Desktop이 내부적으로 작은 Linux VM을 돌린다는 겁니다. 그러니까 Windows에서는 어차피 컨테이너가 VM 안에서 돌아가고 있는 셈입니다.

보다시피 컨테이너의 호환성은 실행 환경에 따라 크게 달라집니다
# Docker란?
Docker는 애플리케이션을 패키징하고, 배포하고, 실행하는 플랫폼입니다. 쉽게 말해 여러 컨테이너 구현체 중 하나이고, 컨테이너를 처음 만든 것도 아닙니다. 컨테이너의 바탕이 되는 커널 기능은 이미 몇 년 전부터 있었고, LXC(Linux Containers)는 Docker가 나오기 전부터 그 기능을 쓰고 있었습니다. 2013년에 나온 Docker가 한 일은 그 기능들을 개발자가 정말 쓰고 싶어 할 만한 워크플로로 묶은 것입니다:
- Dockerfile: 이미지를 빌드하는 방법을 코드로 작성
- 이미지 레이어: 캐시하고 재사용할 수 있는 레이어로 이미지를 빌드
- Docker Hub: 다른 사람들과 이미지를 공유. 이미지용 GitHub 같은 느낌
- CLI: 간단한 명령어 몇 개로 컨테이너를 빌드, 공유, 실행

앱을 이렇게 쉽게 패키징하고, 공유하고, 배포할 수 있다는 건 당시에는 대단한 일이었고, 그래서 Docker는 정말 빠르게 퍼졌습니다.

지금은 Docker 말고도 Podman, CRI-O 같은 선택지가 있습니다. 제가 이해한 바로는 OCI(Open Container Initiative)가 컨테이너 이미지와 런타임의 표준 형식을 정의해 둔 덕분에 모두 같은 이미지를 쓸 수 있습니다. 그래서 제가 Docker로 빌드한 이미지를 Podman이나 Kubernetes 클러스터에서도 실행할 수 있습니다.

# 작동 방식
## 이미지, 레지스트리, 컨테이너
알아야 할 것은 세 가지입니다:
- 이미지: 애플리케이션, 애플리케이션에 필요한 파일 시스템 전체, 그리고 어떤 명령어를 실행하고 어떤 포트를 쓰는지 같은 메타데이터를 묶은 패키지를 가리킵니다. zip 파일이나 tarball과 비슷한 것이라고 이해하면 편합니다. 이미지는 읽기 전용이고, 한번 빌드하면 바뀌지 않습니다.
- 레지스트리: 이미지를 저장하는 곳을 가리킵니다. 한 컴퓨터에서 레지스트리로 이미지를 푸시(push)하고, 다른 컴퓨터에서 풀(pull)받을 수 있습니다. 기본 공개 레지스트리는 Docker Hub이고, GitHub Container Registry나 Amazon ECR, 직접 호스팅하는 레지스트리도 있습니다.
- 컨테이너: 실행 중인 이미지 인스턴스를 가리킵니다. Docker는 이미지 위에 쓰기 가능한 얇은 레이어를 하나 얹고 프로세스를 시작합니다.

저는 이렇게 기억하고 있습니다. 이미지와 컨테이너의 관계는 프로그램과 프로세스의 관계(또는 클래스와 객체의 관계)와 같습니다. 이미지 하나로 컨테이너 여러 개를 동시에 돌릴 수 있고, 컨테이너마다 running이나 exited 같은 자기 상태가 있습니다. 차이점이 몇 가지 더 있습니다:
- 이미지는 이름과 태그로 구분합니다(예: `nginx:1.25-alpine`). 컨테이너는 ID나 이름으로 구분합니다.
- 이미지는 레지스트리로 공유합니다. 컨테이너는 호스트 하나에만 있고 공유되지 않습니다.

## Docker의 클라이언트-서버 구조
![dockerClientServerArchitecture](_posts/images/dockerClientServerArchitecture.png)

`docker` 명령어를 입력했을 때 실제로 컨테이너를 실행하는 건 `docker` 프로그램이 아니라는 사실 알고 계셨나요? 터미널에서실행되는 `docker`는 클라이언트일 뿐입니다. REST API로 Docker 데몬(`dockerd`)에 요청을 보내면, 실제 작업은 데몬이 합니다. 데몬은 이미지를 빌드하고, 로컬 이미지 저장소를 관리하고, 컨테이너를 만들어 실행하고, 레지스트리와 통신합니다. API로 통신하기 때문에 클라이언트와 데몬이 같은 컴퓨터에 있을 필요도 없습니다.

Linux에서 `docker` 명령어에 대부분 `sudo`가 필요한 것도 이 때문입니다. 클라이언트는 소켓(/var/run/docker.sock)으로 데몬과 통신합니다. Docker의 [설치 후 설정 가이드](https://docs.docker.com/engine/install/linux-postinstall/)에 따르면 이 소켓의 소유자는 root라서, 다른 사용자는 `docker` 그룹에 속해 있지 않으면 `sudo`를 써야만 접근할 수 있습니다.

## Build, Ship, Run
![dockerBuildShipRun](_posts/images/dockerBuildShipRun.png)

### 설치
Docker 공식 문서에 Ubuntu에 Docker를 설치하는 [가이드](https://docs.docker.com/engine/install/ubuntu/)가 있습니다. 가이드에는 설치 방법이 몇 가지 나와 있습니다. 그중 "Install using the apt repository" 방법으로 설치하면 나중에 Docker를 `apt`로 업데이트할 수도 있습니다.

간단히 정리하면 다음과 같습니다:
1. 충돌하는 패키지 제거하기 (Ubuntu에서 제공하는 `docker.io` 패키지도 그중 하나)
2. Docker의 `apt` 저장소 설정하기 (명령어는 가이드에 있음)
3. Docker 패키지 설치하기
4. `hello-world` 이미지를 실행해서 잘 동작하는지 확인하기

저장소를 설정하고 나면 3, 4단계는 명령어 두 개로 끝납니다:
```bash
sudo apt install docker-ce docker-ce-cli containerd.io docker-buildx-plugin docker-compose-plugin
sudo docker run hello-world
```

### 빌드 (Build)
이미지 빌드는 Dockerfile에서 시작합니다. Docker 공식 문서에 Dockerfile을 처음부터 작성해 보는 [가이드](https://docs.docker.com/learn/content/write-your-first-dockerfile/)가 있습니다. 여기에는 문서에서 특히 유용했던 부분을 적어 두었습니다.

이미지를 빌드하는 명령어는 `docker build -t <image-name> .`입니다:
- `-t`: 이미지 이름을 지정
- `-f`: Dockerfile 위치를 지정. 기본값이 `./Dockerfile`이라 보통은 생략해도 됨
- 맨 끝의 `.`: 빌드 컨텍스트. 빌드할 때 쓸 수 있는 파일들이 있는 디렉터리

Dockerfile 인스트럭션(instruction) 중 가장 자주 나오는 것들입니다 (전체 목록은 [Dockerfile 레퍼런스](https://docs.docker.com/reference/dockerfile/)에 있습니다):
- `FROM`: 베이스 이미지를 지정. 모든 빌드의 시작점
- `WORKDIR`: 그 뒤에 나오는 인스트럭션의 작업 디렉터리를 지정 (`cd`와 비슷함)
- `COPY` / `ADD`: 이미지에 파일을 추가
- `RUN`: 빌드 중에 명령어를 실행 (예: `apt-get update -y`)
- `ENV`: 환경 변수를 설정. 빌드할 때도, 실행할 때도 유지됨
- `USER`: 그 뒤에 나오는 인스트럭션과 컨테이너를 어떤 사용자로 실행할지 지정 (기본값은 root)
- `EXPOSE`: 앱이 어떤 포트를 쓰는지 문서로 남김. 실제로 포트를 열어 주지는 않음
- `CMD`: 컨테이너가 시작될 때 실행되는 기본 명령어. 덮어쓸 수 있음
- `ENTRYPOINT`: 항상 실행되는 실행 파일. `CMD`를 인자로 받음

#### 빌드 컨텍스트와 .dockerignore
빌드 명령어 끝에 있는 `.`이 빌드할 때 어떤 파일을 쓸 수 있는지 결정합니다. [가이드의 이 부분](https://docs.docker.com/learn/content/write-your-first-dockerfile/#the-build-context-and-dockerignore)을 짧게 요약하면 다음과 같습니다:
- `COPY`는 빌드 컨텍스트 안에 있는 파일에만 접근할 수 있습니다. 그래서 `COPY ../secret ./` 같은 건 동작하지 않습니다.
- 필요 없는 파일(로그, 빌드 결과물, 로컬 `node_modules`)은 빌드를 느리게 만들 수 있고, `.env` 같은 비밀 파일이 실수로 이미지에 들어갈 수도 있습니다.
- 빌드 컨텍스트 루트에 `.dockerignore` 파일을 두면 그런 파일을 제외할 수 있습니다.
- `.gitignore`와 비슷하게 생겼지만, 이름만 적으면 루트에 있는 것만 제외됩니다. `node_modules`라고 적으면 `./node_modules`는 제외되지만 `./backend/node_modules`는 제외되지 않습니다. `**/node_modules`라고 적으면 어디에 있든 제외됩니다.

### 공유 (Ship)
```bash
sudo docker search ubuntu   # Docker Hub에서 검색
sudo docker pull ubuntu     # 이미지를 로컬 이미지 저장소로 다운로드
sudo docker login
sudo docker push <dockerhub-username>/<image-name>:<tag>
```
푸시는 이미지 이름이 규칙에 맞아야만 됩니다([이름 규칙](#컨테이너-이미지-이름-규칙) 참고). 로그인부터 이미지 푸시까지의 전체 과정은 Docker 공식 문서의 [가이드](https://docs.docker.com/learn/content/share-your-image-on-docker-hub/)에 나와 있습니다.

### 실행 (Run)
컨테이너는 몇 가지 상태를 거치고, 단계마다 명령어가 있습니다:
```bash
sudo docker create --name web -p 8080:80 nginx:1.25   # 생성만 함, 상태: Created
sudo docker ps -a                                     # docker ps만 쓰면 실행 중인 컨테이너만 나옴
sudo docker start web                                 # Created/Exited -> Running
sudo docker stop web                                  # SIGTERM을 보내고, 제때 안 멈추면 SIGKILL
sudo docker rm web                                    # 컨테이너 삭제 (이미지는 남아 있음)
```
`docker create`는 먼저 로컬 이미지 저장소에서 이미지를 찾습니다. 없으면 Docker Hub에서 풀한 다음 컨테이너를 만듭니다. 이때까지는 아직 아무것도 실행되지 않은 상태입니다.

대부분은 `docker run`이면 충분합니다. 풀(필요하면), 생성, 시작을 한 줄로 다 해 주기 때문입니다.
```bash
# 백그라운드에서 도는 nginx, http://localhost:8080 으로 접속 가능
sudo docker run -d --name web -p 8080:80 nginx:1.25

# 한 번 쓰고 버리는 Ubuntu 셸, 종료하면 컨테이너가 삭제됨
sudo docker run -it --rm ubuntu:22.04 bash
```
자주 쓰는 `docker run` 옵션:
- `-d`: detached, 백그라운드에서 실행
- `-p HOST:CONTAINER`: 컨테이너의 포트를 호스트에 공개
- `--name`: 컨테이너 이름을 지정
- `-e KEY=VAL`: 환경 변수를 설정
- `--rm`: 컨테이너가 종료되면 삭제 (간단히 테스트할 때 정말 편함)
- `-it`: interactive + TTY, 셸을 쓸 때 필요
- `--restart`: 재시작 정책 (예: `always`)

### 실행 중인 컨테이너 안으로 들어가기
```bash
sudo docker exec -it web bash                  # 컨테이너 안에서 셸 열기
sudo docker exec web ls /etc/nginx             # 명령어 하나만 실행
sudo docker logs -f --tail 100 web             # 출력만 지켜보기
sudo docker cp web:/etc/nginx/nginx.conf ./    # 파일 복사 (멈춘 컨테이너에서도 됨)
```
`exec`와 `attach`는 헷갈리기 쉽습니다:
- `docker exec`는 컨테이너 안에 새 프로세스를 시작합니다. `exit`하면 그 프로세스만 끝나고 컨테이너는 계속 돌아갑니다. 컨테이너 안에서 셸을 쓸 때는 보통 이 방법을 씁니다.
- `docker attach`는 터미널을 컨테이너의 메인 프로세스(PID 1)에 연결합니다. 여기서 Ctrl+C를 누르면 메인 프로세스가 멈추면서 컨테이너까지 통째로 멈출 수 있습니다. Ctrl+P를 누르고 Ctrl+Q를 누르면 안전하게 빠져나올 수 있습니다 (컨테이너를 `-it`로 시작했을 때만 됩니다).

그리고 모든 이미지에 `bash`가 있는 건 아닙니다. Alpine 기반 이미지에는 `sh`만 있습니다.

# 컨테이너 이미지 이름 규칙
이미지 이름은 최대 네 부분으로 이루어집니다:
```text
registry/namespace/repository:tag
docker.io/library/ubuntu:latest
```
- registry: 이미지가 저장된 곳. 생략하면 Docker Hub(`docker.io`)를 씁니다. `localhost:5000/my-app`처럼 포트가 붙을 수도 있습니다.
- namespace: 이미지를 소유한 사용자나 조직. Docker Hub에서는 생략하면 공식 이미지가 모여 있는 `library`를 씁니다.
- repository: 이미지의 이름
- tag: 버전. 생략하면 `latest`를 씁니다.

그래서 `docker pull ubuntu`를 실행하면 Docker가 빈칸을 하나씩 채웁니다:
1. `ubuntu`가 `ubuntu:latest`가 됨
2. `ubuntu:latest`가 `library/ubuntu:latest`가 됨
3. `library/ubuntu:latest`를 Docker Hub에서 `docker.io/library/ubuntu:latest`로 풀함

`docker pull`의 출력에서도 이 과정이 보입니다:
```
$ sudo docker pull ubuntu
Using default tag: latest
latest: Pulling from library/ubuntu
061e132f6062: Pull complete
07873f573b71: Pull complete
9598104fee80: Download complete
Digest: sha256:a8417def3fc37c2d8cf513fe69ef871d415a45a27847779fae461c5047710edd
Status: Downloaded newer image for ubuntu:latest
docker.io/library/ubuntu:latest
```

기억해 둘 것이 두 가지 있습니다:
- `latest`는 최신 버전이라는 뜻 같지만 아닙니다. 그냥 기본 태그 이름입니다. 마지막으로 `latest` 태그를 달고 푸시된 이미지를 가리킬 뿐이라, 최신 버전이 아닐 수도 있습니다. 언제 빌드해도 같은 결과가 나오게 하려면 `nginx:1.25-alpine`처럼 구체적인 태그를 쓰는 편이 낫습니다.
- `library`에는 푸시할 수 없습니다. 이미지 이름에 네임스페이스가 없으면 Docker는 `ubuntu` 때와 똑같이 `library`를 채워 넣고 공식 이미지 쪽으로 푸시하려고 합니다. 그건 Docker만 할 수 있는 일이라 푸시가 거부됩니다. 제 계정으로 푸시하려면 `<dockerhub-username>/<image-name>:<tag>`처럼 이름에 제 Docker Hub 사용자 이름이 들어가야 합니다. 이미 있는 이미지에 새 이름을 붙일 때는 `docker tag`를 씁니다.

# 마치며
컨테이너는 자기 환경을 들고 다니는 격리된 프로세스이고, 이미지는 그 컨테이너를 실행하는 데 쓰는 읽기 전용 패키지이고, Docker는 이것들을 빌드하고 공유하고 실행하는 도구 중 하나입니다. 이미지 이름도 결국 `registry/namespace/repository:tag`에서 빈칸 몇 개를 Docker가 채워 주는 것뿐입니다.

이렇게 글로 적으면서 기초를 한번 훑어보고 복습할 수 있었습니다. 자주 쓰는 도구 밑에서 무슨 일이 일어나고 있는지 들여다보니 꽤 놀라웠습니다. 무슨 일이 일어나는지 큰 그림을 알고 나면 기본적인 문법과 사용법을 기억하기 더 쉬워진다는 건 덤이고요.

# 참고 자료
- https://docs.docker.com/engine/
- https://docs.docker.com/engine/install/ubuntu/
- https://docs.docker.com/learn/content/write-your-first-dockerfile/
- https://docs.docker.com/learn/content/share-your-image-on-docker-hub/
- https://docs.docker.com/reference/cli/docker/
- https://docs.docker.com/reference/dockerfile/
- https://opencontainers.org/
