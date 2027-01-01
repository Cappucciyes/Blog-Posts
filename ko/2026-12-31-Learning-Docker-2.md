---
layout: post
date: 2027-01-01
series: Docker를 알아보자
tags:
  - Docker
  - Dockerfile
title: "Docker를 알아보자 2편: CMD와 ENTRYPOINT"
description: "docker run에 넘긴 인자는 CMD를 대체하지만 ENTRYPOINT에는 뒤에 붙습니다. 둘을 같이 쓰는 법과 exec, shell 형식 차이도 정리했습니다."
lang: ko
---
# 들어가며
Dockerfile을 보다 보면 `CMD`로 끝나는 것도 있고:
```dockerfile
CMD ["node", "src/index.js"]
```
`ENTRYPOINT`로 끝나는 것도 있습니다:
```dockerfile
ENTRYPOINT ["node", "src/index.js"]
```

공식 문서에서는 `CMD`와 `ENTRYPOINT`를 이렇게 설명합니다:
> ENTRYPOINT
>
> An `ENTRYPOINT` allows you to configure a container that will run as an executable.
> 
> 출처: [링크](https://docs.docker.com/reference/dockerfile/#entrypoint), 2026-12-31

> CMD
>
> The `CMD` instruction sets the command to be executed when running a container from an image.
> 
> 출처: [링크](https://docs.docker.com/reference/dockerfile/#cmd), 2026-12-31

설명과 예시만 보면 둘 다 하는 일 컨테이너가 시작되자마자 명령어를 실행하는 것 처럼 보입니다. 보통은 애플리케이션을 시작하는 명령어를 넣는 듯 합니다. 그런데 문서에서 굳이 둘을 따로 다르게 설명하는 걸 보면 알 수 있듯이, `CMD` 와 `ENTRYPOINT` 는 분명한 차이가 있습니다.

이 글은 `CMD`와 `ENTRYPOINT`가 어떻게 다른지, 각각 언제 쓰면 좋을지를 제가 이해한 대로 정리한 글입니다.

# CMD
`CMD`는 설명 그대로 컨테이너가 시작될 때 실행할 명령어(아마 애플리케이션을 실행하는 명령어겠죠)를 설정할 수 있는 인스트럭션(instruction)입니다.

다만 `CMD`으로 설정하는 건 기본값으로 실행 될 명령어를 설정하는 겁니다. `docker run`에서 이미지 이름 뒤에 뭔가를 적으면 `CMD` 대신 해당 명령어가 실행됩니다. Dockerfile이 `CMD ["/bin/bash"]`로 끝나는 이미지로 공식 Ubuntu 이미지(태그: 24.04, [출처](https://git.launchpad.net/cloud-images/+oci/ubuntu-base/tree/Dockerfile?h=noble-24.04))가 있습니다:
```dockerfile
FROM scratch
ARG RELEASE
ARG LAUNCHPAD_BUILD_ARCH
LABEL org.opencontainers.image.version=$RELEASE
ADD ubuntu-*-oci-$LAUNCHPAD_BUILD_ARCH-root.tar.gz /
CMD ["/bin/bash"]
```

간단한 실험으로 이 이미지를 두 번 실행해 봤습니다. 한 번은 그대로, 한 번은 이미지 이름 뒤에 `ls /`를 붙여서요:
```bash
docker pull ubuntu:24.04                # 이미지 다운로드
docker run --rm -it ubuntu:24.04        # /bin/bash가 실행되면서 셸이 열림
docker run --rm -it ubuntu:24.04 ls /   # 대신 ls /가 실행되고 바로 종료됨
```

첫 번째 `docker run`은 bash를 실행했기 때문에 컨테이너 안의 셸로 들어갔습니다. `root@70e93d4e232c`가 컨테이너의 프롬프트이고, `exit`이나 Ctrl+D로 빠져나올 수 있습니다:
![dockerCMDExampleShell](_posts/images/dockerCMDExampleShell.png)

두 번째는 같은 이미지인데도 `/bin/bash` 자리에 `ls /`가 들어가서 bash는 아예 실행되지도 않았습니다. 컨테이너 안에서 `ls`가 파일 목록만 출력하고 바로 끝납니다:
![dockerCMDExampleLs](_posts/images/dockerCMDExampleLs.png)

`CMD`는 해당 이미지로 다른 걸 실행하고 싶어 하는 사람이 있을 만할 때 잘 맞습니다. 일단 기본값만 정해두고, 필요하면 다른 작업을 할 수 있게끔 합니다.

참고로 적어 두는 `docker run` 명령어 옵션들입니다:
- `--rm`: 안에서 돌던 프로그램이 끝나면 컨테이너를 삭제합니다. 이 옵션이 없으면 `docker run`을 할 때마다 멈춘 컨테이너가 하나씩 남아서 `docker ps -a`에 계속 쌓입니다.
- `-it`: `-i`는 입력을 열어 두고, `-t`는 컨테이너에 터미널을 붙여 줍니다. 덕분에 셸에 명령어를 입력할 수 있습니다. 처음에는 `-it`를 빼도 입력만 못 할 뿐 컨테이너는 계속 떠 있을 줄 알았는데, 바로 멈추더라고요. `-i`가 없으면 Docker가 bash에 빈 입력(`/dev/null`)을 주기 때문에, bash는 입력이 끝난 줄 알고 종료됩니다. 메인 프로세스가 끝났으니 컨테이너도 같이 멈추고요.

# ENTRYPOINT
`ENTRYPOINT` 설명에는 컨테이너가 "실행 파일처럼 실행된다(will run as an executable)"고 나옵니다. 처음에는 이 말이 헷갈렸습니다. 컨테이너는 원래 프로세스나 실행 파일처럼 돌아가는 거라고 생각했는데, 이 설명은 `ENTRYPOINT`가 없으면 그렇지 않다는 말처럼 들렸거든요.

그런데 그것보다 정확히는 컨테이너 자체를 `ls`나 `cat` 같은 실행 파일처럼 사용하고 싶을 때 `ENTRYPOINT`를 쓴다는 뜻이었습니다.

`CMD`와의 차이는 이미지 이름 뒤에 적은 걸 Docker가 어떻게 다루느냐에 있습니다. `CMD`만 있으면 원래 명령어를 대체하는 새 명령어가 됩니다. `ENTRYPOINT`가 있으면 맨 끝에 인자로 붙습니다. 터미널에서 프로그램에 인자를 넘길 때와 똑같습니다.
```dockerfile
FROM ubuntu:24.04
ENTRYPOINT ["echo", "hello from ENTRYPOINT"]
```

실험으로 이미지를 네 번 실행해 봤습니다. 먼저 그대로 실행하고, 이미지 이름 뒤에 `bye`와 `ls /`를 각각 붙여 보고, 마지막에는 `--entrypoint`를 썼습니다:
```bash
docker build -t entrypoint-demo .
docker run --rm entrypoint-demo                     # hello from ENTRYPOINT
docker run --rm entrypoint-demo bye                 # hello from ENTRYPOINT bye    (맨 끝에 붙음)
docker run --rm entrypoint-demo ls /                # hello from ENTRYPOINT ls /   (ls는 실행되지 않음)
docker run --rm --entrypoint ls entrypoint-demo /   # / 안의 파일 목록   (--entrypoint로 대체됨)
```

처음 세 번은 이미지 이름 뒤에 적은 게 그대로 맨 끝에 붙었습니다:
![dockerENTRYPOINTDemoArgs](_posts/images/dockerENTRYPOINTDemoArgs.png)

`CMD` 때는 `ls /`가 파일 목록을 보여 줬습니다. 여기서는 `ls`도 `/`도 `echo`가 출력할 단어일 뿐입니다.

`ENTRYPOINT`도 바꿀 수는 있습니다. 대신 `--entrypoint`로 콕 집어서 바꿔야 합니다. 이번에는 `ls`가 진짜로 실행돼서 파일 목록이 나왔습니다 (여기에는 앞부분만 넣었습니다):
![dockerENTRYPOINTDemoOverride](_posts/images/dockerENTRYPOINTDemoOverride.png)

```text
$ docker run --rm --entrypoint ls entrypoint-demo /
bin
boot
dev
etc
...
```

그래서 이를 통해 `ENTRYPOINT`는 항상 같은 프로그램을 실행하는 도구 같은 이미지를 만드려고 할 때 유용할 것 같다는 생각이 들었습니다.

실제로 쓰이는 예로는 AWS CLI 이미지가 있습니다. [Dockerfile](https://github.com/aws/aws-cli/blob/v2/docker/Dockerfile)이 `ENTRYPOINT ["/usr/local/bin/aws"]`로 끝나고 `CMD`는 없어서, 이미지 이름 뒤에 적은 건 전부 `aws`로 넘어갑니다:
```bash
docker run --rm amazon/aws-cli --version   # aws --version
docker run --rm amazon/aws-cli s3 help     # aws s3 help
```

## 베이스 이미지의 CMD는 어떻게 될까?
`entrypoint-demo`는 `ubuntu:24.04`로 만든 이미지이고, `ubuntu:24.04`에는 이미 `CMD ["/bin/bash"]`가 있습니다. 그런데 `entrypoint-demo`를 실행할 때 `hello from ENTRYPOINT /bin/bash`가 출력되지 않은 것을 볼 수 있습니다. 이는 새 이미지의 Dockerfile에 `ENTRYPOINT`를 설정하면 베이스 이미지에서 물려받은 `CMD`가 초기화되기 때문입니다([출처](https://docs.docker.com/reference/dockerfile/#understand-how-cmd-and-entrypoint-interact)). 새 이미지에도 `CMD`가 필요하면 거기에 다시 적어 줘야 합니다.

하지만 새 이미지의 Dockerfile에 `CMD`를 작성해도 베이스 이미지의 `ENTRYPOINT`는 그대로 남습니다. 베이스 이미지에 `CMD`가 더 어울리는 이유가 하나 더 있는 셈입니다. 만약 `ubuntu`가 `ENTRYPOINT ["/bin/bash"]`로 끝났다면, 그 위에 만든 앱은 제대로 돌아가지 않았을 겁니다:
```dockerfile
FROM ubuntu:24.04
# /bin/bash node src/index.js가 실행됨
CMD ["node", "src/index.js"]
```
bash가 `node`를 셸 스크립트로 실행하려다 실패하니까요. `ubuntu`로 이미지를 만들 때마다 그 `ENTRYPOINT`부터 지우거나 바꿔야 했을 겁니다.

# 둘 다 쓰면?
Dockerfile에 둘 다 있으면 `CMD`는 더 이상 혼자 실행되는 명령어가 아닙니다. `ENTRYPOINT`의 기본 인자가 됩니다.

`ping`으로 만든 간단한 예시입니다:
```dockerfile
FROM alpine:3.20
ENTRYPOINT ["ping", "-c", "3"]
CMD ["localhost"]
```
- `ENTRYPOINT`는 고정된 부분입니다. `ping -c 3`은 핑을 3번 보내고 멈춥니다.
- `CMD`는 바꿀 수 있는 부분입니다. 여기서는 핑을 보낼 주소이고, 기본값은 `localhost`입니다.

이 이미지도 두 번 실행해 봤습니다. 처음에는 이미지 이름 뒤에 아무것도 적지 않았고, 그다음에는 `8.8.8.8`(Google의 공개 DNS 서버)을 적었습니다:
```bash
docker build -t ping-demo .
docker run --rm ping-demo            # ping -c 3 localhost
docker run --rm ping-demo 8.8.8.8    # ping -c 3 8.8.8.8   (CMD만 대체됨)
```

아무것도 적지 않으면 `CMD`에 적혀있는 대로 `localhost`로 핑을 보냅니다:
![dockerPingDemoDefault](_posts/images/dockerPingDemoDefault.png)

```text
$ docker run --rm ping-demo
PING localhost (::1): 56 data bytes
64 bytes from ::1: seq=0 ttl=64 time=0.023 ms
64 bytes from ::1: seq=1 ttl=64 time=0.035 ms
64 bytes from ::1: seq=2 ttl=64 time=0.035 ms

--- localhost ping statistics ---
3 packets transmitted, 3 packets received, 0% packet loss
round-trip min/avg/max = 0.023/0.031/0.035 ms
```

이미지 이름 뒤에 `8.8.8.8`을 적으면 `CMD`의 `localhost` 대신 `8.8.8.8`로 핑을 보냅니다. `ping -c 3`은 그대로입니다:
![dockerPingDemoOverride](_posts/images/dockerPingDemoOverride.png)

```text
$ docker run --rm ping-demo 8.8.8.8
PING 8.8.8.8 (8.8.8.8): 56 data bytes
64 bytes from 8.8.8.8: seq=0 ttl=114 time=31.006 ms
64 bytes from 8.8.8.8: seq=1 ttl=114 time=31.612 ms
64 bytes from 8.8.8.8: seq=2 ttl=114 time=30.600 ms

--- 8.8.8.8 ping statistics ---
3 packets transmitted, 3 packets received, 0% packet loss
round-trip min/avg/max = 30.600/31.072/31.612 ms
```

이련 형식으로 Dockerfile을 작성하는 것은 실행할 프로그램을 `ENTRYPOINT`로 고정시키고면서 파라미터같이 필요에 따라 바꿀 수 있는 값은 `CMD`로 기본값을 지정할 수 있어 유용한 것 같습니다.

신기한 것은 Dockerfile에서 둘 중 뭘 먼저 적는지는 상관이 없다는 점입니다. `ping-demo`의 두 줄을 서로 바꿔도 똑같이 `ping -c 3 localhost`가 실행됩니다:
```dockerfile
FROM alpine:3.20
CMD ["localhost"]
ENTRYPOINT ["ping", "-c", "3"]
```
이미지는 위에서 아래로 한 줄씩 빌드되는 것을 생각하면 참 의아합니다. 다만 모든 줄이 이미지에 파일을 추가하는 건 아닙니다. 이미지는 두 부분으로 이루어져 있습니다:
- 레이어(파일): `RUN`, `COPY`, `ADD`가 추가하는 부분입니다. 차곡차곡 쌓이기 때문에 순서가 중요합니다.
- 설정(config): `CMD`와 `ENTRYPOINT`가 들어가는 부분입니다. 각자 자리가 하나씩 정해져 있어서 어느 쪽을 먼저 채우든 상관없습니다.

`docker history`를 보면 확인할 수 있습니다. Dockerfile의 모든 인스트럭션이 최신순으로 나오고, `alpine` 이미지에서 온 `CMD`까지 보입니다:
![dockerPingDemoHistory](_posts/images/dockerPingDemoHistory.png)

중요한 항목 두 개만 보면 이렇습니다:
```text
$ docker history ping-demo
CREATED BY                                      SIZE
ENTRYPOINT ["ping" "-c" "3"]                    0B
CMD ["localhost"]                               0B
CMD ["/bin/sh"]                                 0B
ADD alpine-minirootfs-3.20.10-x86_64.tar.gz …   8.47MB
```
`CMD`와 `ENTRYPOINT`는 설정만 바꾸고 파일은 추가하지 않아서 전부 `0B`입니다. 용량을 차지하는 건 Alpine의 파일을 추가하는 `ADD`뿐입니다.

`CMD`와 `ENTRYPOINT`는 빌드할 때 실행되지도 않습니다. 컨테이너가 시작될 때 Docker가 둘을 명령어 하나로 합치는데, 항상 `ENTRYPOINT` 뒤에 `CMD`가 따라옵니다.

# CMD나 ENTRYPOINT가 여러 개라면?
Dockerfile 하나에 `CMD`와 `ENTRYPOINT`가 여러 개씩 있으면 어떻게 될까요? 예를 들면 이런 식으로요:
```dockerfile
FROM ubuntu:24.04
ENTRYPOINT ["echo", "not testing:"]
CMD ["hello world"]
CMD ["hello me"]
ENTRYPOINT ["echo", "testing:"]
```

이것도 간단한 실험으로 확인해 봤습니다:
```bash
docker build -t last-wins-demo .
docker run --rm last-wins-demo   # testing: hello me
```
![dockerMultipleCMDandENTRYPOINT](_posts/images/dockerMultipleCMDandENTRYPOINT.png)

```text
$ docker build -t last-wins-demo .
...
2 warnings found (use docker --debug to expand):
- MultipleInstructionsDisallowed: Multiple CMD instructions should not be used in the same stage because only the last one will be used (line 3)
- MultipleInstructionsDisallowed: Multiple ENTRYPOINT instructions should not be used in the same stage because only the last one will be used (line 2)

$ docker run --rm last-wins-demo
testing: hello me
```

마지막 `CMD`와 마지막 `ENTRYPOINT`만 쓰여서 `testing: hello me`만 출력됐습니다. 빌드할 때 Docker가 둘 다 경고로 알려주는 것을 볼 수 있습니다. ("only the last one will be used").

이는 설정에 자리가 하나씩밖에 없어서, 새로 적은 줄이 이전 값을 덮어쓰기 때문입니다. 최종 값은 `docker inspect` 출력의 `Entrypoint`와 `Cmd`에서 볼 수 있습니다:
![dockerLastWinsDemoInspect](_posts/images/dockerLastWinsDemoInspect.png)

```text
$ docker inspect last-wins-demo
...
"Entrypoint": [
    "echo",
    "testing:"
],
"Cmd": [
    "hello me"
],
...
```
컨테이너는 메인 프로세스 하나를 중심으로 돌아가기 때문에 자리도 하나씩이면 충분합니다. Docker가 `CMD`를 전부 실행한다면 차례대로 실행할지 한꺼번에 실행할지, 그중 하나가 실패하면 어떻게 할지까지 Docker가 추측해야 합니다.

# CMD와 ENTRYPOINT를 작성하는 두 가지 방법
`CMD`와 `ENTRYPOINT`에 들어갈 명령어는 exec 형식이나 shell 형식으로 적을 수 있습니다:
```dockerfile
# exec 형식 (JSON 배열)
CMD ["node", "src/index.js"]

# shell 형식
CMD node src/index.js
```
exec 형식으로 적으면 Docker가 `node src/index.js`를 직접 실행합니다. shell 형식으로 적으면 셸을 한 번 거치기 때문에, 실제로는 `/bin/sh -c 'node src/index.js'`가 실행됩니다.

exec 형식:
- 장점:
    - 앱이 메인 프로세스(PID 1)라서 `docker stop`이 보내는 종료 시그널을 직접 받습니다.
    - 셸이 없는 이미지에서도 동작합니다.
- 단점:
    - 변수(`$HOME`), 파이프, `&&` 같은 셸 기능을 쓸 수 없습니다. `CMD ["echo", "$HOME"]`은 글자 그대로 `$HOME`을 출력합니다.
    - 올바른 JSON이어야 합니다. 작은따옴표를 쓰거나 같은 줄에 주석을 달면 Docker가 shell 형식으로 처리합니다.

shell 형식:
- 장점:
    - 셸 기능을 쓸 수 있고, 터미널에 입력할 때처럼 적으면 됩니다.
- 단점:
    - 보통 셸이 메인 프로세스가 되기 때문에 종료 시그널이 앱까지 가지 않을 수 있습니다.
    - 이미지에 셸이 있어야 합니다.

어떤 형식으로 적었는지에 따라 `ENTRYPOINT`와 `CMD`가 합쳐지는 방식도 달라집니다. [Docker 공식 문서](https://docs.docker.com/reference/dockerfile/#understand-how-cmd-and-entrypoint-interact)에 표로 잘 정리되어 있습니다. 각 칸에 적힌 것이 실제로 실행되는 명령어입니다:

|                              | `ENTRYPOINT` 없음            | `ENTRYPOINT exec_entry p1_entry` (shell 형식) | `ENTRYPOINT ["exec_entry", "p1_entry"]` (exec 형식) |
| ---------------------------- | ---------------------------- | --------------------------------------------- | --------------------------------------------------- |
| `CMD` 없음                   | 에러, 허용되지 않음          | `/bin/sh -c exec_entry p1_entry`              | `exec_entry p1_entry`                               |
| `CMD ["exec_cmd", "p1_cmd"]` | `exec_cmd p1_cmd`            | `/bin/sh -c exec_entry p1_entry`              | `exec_entry p1_entry exec_cmd p1_cmd`               |
| `CMD exec_cmd p1_cmd`        | `/bin/sh -c exec_cmd p1_cmd` | `/bin/sh -c exec_entry p1_entry`              | `exec_entry p1_entry /bin/sh -c exec_cmd p1_cmd`    |

- `ENTRYPOINT`가 shell 형식이면 `CMD`와 `docker run`에 적은 인자는 무시됩니다.
- `ENTRYPOINT`가 exec 형식이고 `CMD`가 shell 형식이면 `/bin/sh -c ...`가 통째로 인자로 넘어갑니다.

# 정리
처음 문서를 읽었을 때는 `CMD`와 `ENTRYPOINT`가 이름만 다르고 같은 건 줄 알았습니다. 그런데 이것저것 찾아보고 직접 돌려 보니 애초에 용도가 다르다는 것을 알 수 있었습니다. `CMD`는 쉽게 바꿀 수 있는 기본 명령어를 정하고, `ENTRYPOINT`는 `--entrypoint`로 바꾸지 않는 한 항상 실행되는 프로그램을 정합니다. Dockerfile에 둘 다 있으면 `CMD`는 `ENTRYPOINT`의 기본 인자가 됩니다.

지금은 이렇게 정리가 되는 것 같습니다:
- `CMD`는 베이스 이미지처럼 다른 명령어로 바뀔 수도 있는 기본 명령어에 쓰기.
- `ENTRYPOINT`는 항상 같은 프로그램을 실행하는 컨테이너에 쓰고, 기본 인자는 `CMD`에 적기.
- 인자 형식은 둘 다 exec 형식으로 쓰는 것을 기본으로 하기

또한 새로 배운 점은 둘 다 이미지에 저장되는 설정일 뿐이라는 점이었습니다. Dockerfile이라고 하면 레이어를 위에서 아래로 쌓는 것만 떠올렸기 때문에, 두 줄의 순서도 당연히 중요할 줄 알았습니다. 간단한 데모를 돌려 보고 `docker history`와 `docker inspect`로 확인해 보고 나서야 정리가 됐습니다.

# 참고 자료
- https://docs.docker.com/reference/dockerfile/#cmd
- https://docs.docker.com/reference/dockerfile/#entrypoint
- https://docs.docker.com/reference/dockerfile/#understand-how-cmd-and-entrypoint-interact
