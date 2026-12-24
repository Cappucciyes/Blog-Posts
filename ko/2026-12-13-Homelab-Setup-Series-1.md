---
layout: post
date: 2026-12-13
series: 홈랩 구축기
tags:
  - homelab
  - proxmox
  - tailscale
  - https
title: "홈랩 구축기 1편: 기본 세팅"
description: "미니 PC에 Proxmox를 설치하고 포트 포워딩 대신 Tailscale로 외부 접속을 구성했습니다. 웹 GUI HTTPS 인증서도 cron으로 자동 갱신합니다."
lang: ko
---
# 홈랩 구축 시작 계기
Kubernetes나 Kafka 같은 새로 공부할 기술들을 이것저것 테스트해 보기에는 노트북 한 대로는 부족하지요. 그래서 항상 저는 여러 테스트를 해볼 수 있는 홈랩을 구축해 보고 싶었습니다. 어쩌다 보니 나름 싼 가격으로 미니 PC [NUC 15 Pro](https://www.asus.com/displays-desktops/nucs/nuc-mini-pcs/asus-nuc-15-pro/)(Intel Core Ultra 7 255H, RAM 64GB)를 구할 수 있었습니다. 처음에는 RAM이 최소 128GB가 되는 PC를 원했지만, 요즘 그런 PC는 거의 중고차 한 대 값이더라고요;;; 이제 2026년도 끝나가는데, 지금만큼 세팅하기 좋은 때도 없을 것 같았습니다. 이번 세팅은 일단 돌아가게 만드는 것이 목표인 초기 세팅일 뿐이고, 앞으로 계속 홈랩을 업그레이드해 나가고 싶습니다.
# 요구 사항
저는 어디서든 접속할 수 있는 샌드박스 같은 홈랩을 구축하길 바랐습니다. 요구 사항으로 정리해 보면 다음과 같이 정의할 수 있습니다:
1. 이것저것 다운로드하고, 설치하고, 테스트해 볼 수 있는 테스트 환경을 여러 개 만들 수 있어야 함
    1. 필요할 때마다 최소한의 설정으로 새 테스트 환경을 만들 수 있어야 하고, 서버에서 돌아가는 다른 VM이나 테스트 환경에 영향을 주면 안 됨
    2. 다른 환경에 영향을 주지 않고 테스트 환경을 쉽게 내릴 수 있어야 함.
    3. ETC 원칙 - EASIER TO CHANGE를 따를 것
2. 노트북으로 어디서든 이 홈랩에 접속할 수 있어야 함
    1. 보안상 안전해야 함.

## 요구 사항 1 해결하기: VM 여러 개면 되지 않을까?
첫 번째 요구 사항을 보면서, VM을 띄웠다 내렸다 할 수만 있으면 해결되겠다는 생각이 가장 먼저 들었습니다. 의도적으로 서로 의존하게 만들지 않는 이상, VM 한 대나 VM 클러스터로 다른 환경을 건드리지 않고 이것저것 시도해 볼 수 있으니까요. 이런 걸 구축하는 건 처음이라, 가장 많이 쓰이는 하이퍼바이저 중 하나인 Proxmox를 살펴보기로 했습니다.

결론부터 말하면, 아래와 같은 이유로 Proxmox를 계속 쓰기로 했습니다. 지금까지 써 보면서 치명적인 단점이나 불편한 점은 딱히 없더라고요. 좀 더 써 본 뒤, 뭔가 불편한 점들을 발견하면 이 글을 업데이트해서 공유해 드릴 생각입니다.
### 웹 GUI
![proxmoxGUI](https://pve.proxmox.com/mediawiki/images/a/a3/Proxmox-VE-Cluster-Summary.png)
(출처 : https://pve.proxmox.com/wiki/Main_Page)

Proxmox의 관리 콘솔은 웹 GUI 형태로 되어 있고, 처음 Proxmox를 설치할 때 설정한 IP 주소로 접속 및 활용 할 수 있습니다. 접속하기 쉽고 GUI도 비교적 깔끔해서 금방 익숙해질 것 같았습니다. 게다가 온라인에는 웹 GUI의 각 부분이 무슨 역할을 하는지 설명해 주는 자료도 아주 많아 사용법을 익히는 것이 비교적 수월 했어요 (예시: https://www.youtube.com/watch?v=1PGRpx7xgmo) 
### 간단한 설치 방법과 익숙한 환경
Proxmox는 제가 이해한 바로는 Debian 기반 Linux 위에 올라간 가상화 계층입니다. Ubuntu나 Linux Mint를 써 봤다면 익숙할 셸, apt, git 같은 명려어 및 소프트웨어들을 그대로 쓸 수 있습니다.

게다가 몇몇 다른 하이퍼바이저와 달리, 이 소프트웨어 하나만 설치하면 바로 쓸 수 있습니다. 제가 알기로 어떤 하이퍼바이저는 VM을 프로비저닝하는 소프트웨어, VM을 관리하는 소프트웨어 등등 여러 다른 프로그램을 따로따로 설치를 해야 시스템을 관리할 수 있더라고요.
### 잘 정리된 문서와 활발한 커뮤니티
Proxmox는 문서화가 잘 되어 있습니다. 설명에 예제가 붙어 있는 경우가 많고, 그림까지 있는 경우도 있어요. 게다가 문서를 보는 방법도 여러 가지입니다:
- 오프라인: `https://your.proxmox.server:port/pve-docs/index.html`
- 온라인: https://pve.proxmox.com/wiki/Main_Page
- 사본을 갖고 있고 싶다면 [여기](https://www.proxmox.com/en/downloads/proxmox-virtual-environment/documentation)에서 다운로드 가능합니다.

그리고 무엇보다, 크고 활발한 커뮤니티가 있다는 사실은 사용자 입장에서 정말 큰 도움이 됩니다. 뭔가 막히거나 해보고 싶은 것이 있다면 그걸 문장으로 쓰고 끝에 "Proxmox"만 붙여서 구글에 검색해 보세요. 똑같은 고민을 한 사람이 적어도 한 명은 있을 겁니다. 거기에 인터넷의 어느 친절한 분이 짧은 해결 방법이나 도움이 될 힌트도 남겨 두었을 거고요. 더 운이 좋으면 정말 자신에게 꼭 필요한, 꾸준히 관리되는 스크립트나 모드를 발견할 수도 있을 거에요.
## 요구 사항 2 해결하기: 포트 포워딩은 무섭다
학교 강의나 외부 활동 때문에 집 밖에서 작업해야 할 때가 있습니다. 그래서 어디서든 접속할 방법이 필요했습니다.

가장 먼저 떠오른 건 포트 포워딩이었습니다. Windows 원격 접속 기능을 써 보셨다면, 포트 포워딩이 원격 접속을 가장 쉽게 설정하는 방법 중 하나라는 걸 아실 겁니다. 하지만 포트 포워딩을 조사하다 보니, 안전하게 설정하는 방법보다 위험성을 강조하는 글과 자료가 더 많아 선뜻 하기 망설여졌어요. 게다가 포트 포워딩을 제대로, 보안상 안전하게 설정하려면 손이 많이 간다는 것을 이번에 찾아보며 알게 되었습니다. (인증, 홈랩을 나머지 LAN과 분리하기 등).

다른 선택지는 Tailscale이었습니다. 제가 이해하기로 Tailscale은 WireGuard 프로토콜을 기반으로 만들어졌고, 연결하려는 기기들 사이에 종단 간 암호화된 연결을 만들어 줍니다. 대신 제 Tailscale 네트워크("tailnet")에 연결된 기기만 홈랩에 접속할 수 있습니다. 즉, 이미 tailnet에 있는 기기 중 하나를 들고 다니거나, 그런 기기가 없을 때는 지금 쓰는 기기를 tailnet에 추가해야 합니다. 그래도 노트북은 거의 항상 들고 다니니 큰 문제는 아니라고 봤습니다. 그래서 결국 Tailscale을 쓰기로 했습니다.
# Proxmox 세팅 및 설치
<iframe width="560" height="315" src="https://www.youtube-nocookie.com/embed/lFzWDJcRsqo" title="YouTube video player" frameborder="0" allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share" referrerpolicy="strict-origin-when-cross-origin" allowfullscreen></iframe>
Proxmox 세팅은 위 YouTube 영상을 따라 했습니다. VM과 LXC 컨테이너를 만드는 방법까지 알려 줘서 아주 좋은 영상인 것 같습니다.

참고로 2026년 11월 기준, 영상에 나오는 커뮤니티 스크립트 `Proxmox VE Post Install`은 지금은 `PVE Post Install`이라는 이름으로 바뀌었고, [여기](https://community-scripts.org/scripts/post-pve-install)에서 찾을 수 있습니다.
# Tailscale 세팅
Tailscale 세팅은 생각보다 훨씬 간단합니다. 설명이 잘 되어 있는 공식 문서(예: https://tailscale.com/docs/how-to/quickstart)도 있고, 기기별로 Tailscale을 설정하는 방법을 설명하는 튜토리얼과 자료도 아주 많습니다. Tailscale은 기기는 무제한으로, 멤버는 최대 6명까지(2026년 11월 기준) tailnet에 넣을 수 있어서, 제 휴대폰, 노트북, 미니 PC를 묶어 tailnet을 구축했습니다. 

Tailscale을 세팅 한 방법을 정리해보자면, 다음과 같습니다:
1. tailnet에 넣고 싶은 기기에 Tailscale 설치하기
2. Tailscale 실행하기
3. 로그인하기 (tailnet의 다른 기기에서 쓰던 것과 같은 Tailscale 계정으로)
4. tailnet에 추가하고 싶은 모든 기기에 반복하기

## "Potential Security Risk Ahead" 경고 없애기
건너뛰어도 되는 선택 사항이었지만, 노트북에서 웹 GUI로 "안전한" HTTPS 연결을 만들기로 했습니다. 노트북에서 웹 GUI를 열 때마다 제 브라우저한테 막히는 게 짜증나더라고요.
![proxmoxWebGUIAcceptRiskContinue](_posts/images/proxmoxWebGUIAcceptRiskContinue.webp)
(이미지 출처 : https://www.linuxtechi.com/install-proxmox-ve-on-bare-metal/)

브라우저가 웹 GUI 접속을 막는 건, 웹 GUI가 기본적으로 자체 서명된 인증서를 쓰기 때문입니다. 원래라면 이런 웹페이지에 접속하지 못하게 막는 게 맞습니다. 하지만 제가 제 홈랩을 접속하려고 한다는 것을 제가 잘 아는데도 브라우저가 그걸 막는 것 같아서 서럽습니다.

다행히 Tailscale 문서에 해야 할 일을 자세히 설명한 [이 가이드](https://tailscale.com/docs/integrations/proxmox#enable-https-access-to-the-proxmox-web-ui)가 있습니다. 이 단계를 따라 하면 제대로 서명된 인증서를 쉽게 설정할 수 있습니다. 아래는 제가 그 단계를 따라 하면서 겪은 일들입니다.

### 스크립트 작성
스크립트는 [이 가이드](https://tailscale.com/docs/integrations/proxmox#enable-https-access-to-the-proxmox-web-ui)에 있는 걸 그대로 가져왔습니다. 이 스크립트는 Tailscale에 제 미니 PC의 tailnet 이름으로 인증서를 요청하고, Proxmox가 웹 GUI에 그 인증서를 쓰도록 설정합니다. Tailscale의 JSON 출력을 읽는 데 `jq`가 필요해서 먼저 설치했습니다.

```bash
apt -y install jq
```

그다음 스크립트를 `update_cert.sh`로 저장했습니다(전체 경로: `/path/to/scripts/update_cert.sh`).

```bash
#!/bin/bash
NAME="$(tailscale status --json | jq '.Self.DNSName | .[:-1]' -r)"
tailscale cert "${NAME}"
pvenode cert set "${NAME}.crt" "${NAME}.key" --force --restart
```

그런데 처음 이 스크립트를 실행했더니 이런 에러가 났습니다:
![tailscale_getting_tls_cert_failed](_posts/images/tailscale_getting_tls_cert_failed.png)
에러 내용 그대로, 제 Tailscale 계정은 아직 TLS 인증서를 발급받을 수 없는 상태였습니다. 먼저 tailnet에서 HTTPS 인증서를 켜 줘야 합니다:
1. https://console.tailscale.com/admin/dns 열기 (또는 관리 콘솔 -> Network -> DNS)
2. "HTTPS Certificates" 아래의 `Enable HTTPS...` 버튼 누르기

![tailscale_enable_https](_posts/images/tailscale_enable_https.png)

설정을 살짝 고치고 나니 모든 게 원하는 대로 동작했습니다.
![tailscale_getting_tls_cert_worked](_posts/images/tailscale_getting_tls_cert_worked.png)

이번에는 스크립트가 인증서와 키 파일을 만들고, 이를 Proxmox 인증서로 설정한 다음 `pveproxy`를 재시작했습니다. 인증서는 tailnet 이름으로 발급되었기 때문에 `https://<name>.<your-tailnet>.ts.net:8006`으로 접속해야 경고 없이 웹 GUI를 접속 할 수 있습니다.

인증서는 시간이 지나면 만료되기 때문에(Tailscale 인증서는 Let's Encrypt에서 발급되고, 2026년 11월 기준 유효 기간은 90일입니다) 주기적으로 스크립트를 실행시켜 업데이트를 해야합니다. 가이드에서는 cron 작업을 권장하여, 저도 cron으로 자동화 하였습니다. 먼저 스크립트에 실행 권한을 주고 crontab을 엽니다:
```bash
chmod +x /path/to/scripts/update_cert.sh
crontab -e
```
`crontab -e`를 처음 실행하면 에디터를 고르라고 합니다. 저는 Vim을 추천합니다.

그다음 스크립트를 12시간마다(00:00과 12:00) 실행하도록 아래 줄을 추가합니다:
```text
0 */12 * * * /path/to/scripts/update_cert.sh
```
- `--restart` 때문에 실행할 때마다 `pveproxy`가 재시작되니, 하루 두 번 웹 GUI 연결이 잠깐 끊길 수 있습니다.
- 참고로 cron은 root의 홈 폴더에서 스크립트를 실행하기 때문에, 인증서 파일은 `/path/to/scripts/`가 아니라 `/root`에 생깁니다.

# 다음 이야기는 2편에서
지금 세팅은 요구 사항을 충족해서 꽤 만족스럽습니다. 세팅 과정을 거치며 정확히 어떻게 구성할지 정하려고 여러 선택지를 살펴보고 구글링도 엄청 했습니다. 덕분에 다양한 기술을 살펴볼 수 있었고, 네트워크와 가상화 기초도 가볍게 복습할 수 있었습니다. 조사는 힘들었지만, 지금까지 실제로 세팅하는 건 생각보다 훨씬 쉬웠습니다. 제 경험이 조금이나마 도움이 되었기를 바랍니다.

세팅을 마무리하기 전에 추가로 CPU 온도를 확인할 수 있도록 설정하고 싶었습니다. 그 과정은 따로 글 하나로 다루는 게 좋을 것 같아 2편으로 따로 구성하였습니다.
# 참고 자료
- https://tailscale.com/docs/how-to/quickstart
- https://tailscale.com/docs/install/linux
- https://tailscale.com/docs/integrations/proxmox#enable-https-access-to-the-proxmox-web-ui
- https://www.youtube.com/watch?v=lFzWDJcRsqo
- https://www.youtube.com/watch?v=1PGRpx7xgmo
