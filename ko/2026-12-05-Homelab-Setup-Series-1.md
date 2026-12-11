---
layout: post
date: 2026-12-05
series: Setting up My Homelab
tags:
  - homelab
  - proxmox
  - tailscale
  - https
title: "내 홈랩 구축하기 1편: 기본 설정"
lang: ko
---
# 들어가며
Kubernetes나 Kafka 같은 새로운 것들을 이것저것 테스트해 볼 수 있는 홈랩을 구축할 워크스테이션이 필요했습니다. 그리고 [NUC 15 Pro](https://www.asus.com/displays-desktops/nucs/nuc-mini-pcs/asus-nuc-15-pro/)(Intel Core Ultra 7 255H, RAM 64GB)를 장만할 수 있었습니다. 미니 PC의 RAM이 최소 128GB는 되었으면 했지만, 요즘 그런 미니 PC는 중고차 한 대 값과 맞먹습니다. 이제 2026년 말이 되었고, 앞으로도 계속 홈랩을 업그레이드해 나가고 싶습니다.
# 요구 사항
제 홈랩의 목적은 언제 어디서든 접속할 수 있는 샌드박스 환경 같은 것이었습니다. 요구 사항을 나눠 보면 대략 다음과 같습니다:
1. 무언가를 다운로드하거나 설치하거나 테스트해 볼 수 있는 테스트 환경을 여러 개 만들 수 있어야 함
    1. 필요할 때마다 최소한의 설정으로 새 테스트 환경을 만들 수 있어야 하고, 서버에서 실행 중인 다른 VM이나 테스트 환경에 영향을 주지 않아야 함
    2. 다른 환경에 영향을 주지 않고 테스트 환경을 쉽게 내릴 수 있어야 함
    3. 기본적으로 ETC 원칙(EASIER TO CHANGE, 바꾸기 쉽게 만들기)을 따를 것
2. 노트북으로 어디서든 이 홈랩에 접속할 수 있어야 함
    1. 안전해야 함

## 요구 사항 1 해결하기: VM 여러 개면 충분하다
첫 번째 요구 사항을 적고 나서 가장 먼저 떠오른 생각은, VM을 띄웠다 내렸다 할 수 있으면 이 문제가 해결되겠다는 것이었습니다. 일부러 서로 의존하게 만들지 않는 한, VM 하나나 VM 클러스터로 다른 환경에 간섭하지 않고 여러 가지를 시도해 볼 수 있습니다. 이런 걸 구축해 보는 건 처음이라서, 가장 인기 있는 하이퍼바이저 솔루션 중 하나인 Proxmox를 살펴보기로 했습니다.

결론부터 말하자면, 다음과 같은 이유로 Proxmox를 계속 쓰기로 했습니다. 지금까지 Proxmox를 사용하면서 결정적인 단점이나 불편한 점은 찾지 못했습니다. 어쩌면 좀 더 써 본 뒤에 이 글을 업데이트해서 눈에 띄는 단점을 추가할지도 모르겠습니다.
### 웹 GUI
![proxmoxGUI](https://pve.proxmox.com/mediawiki/images/a/a3/Proxmox-VE-Cluster-Summary.png)
(출처 : https://pve.proxmox.com/wiki/Main_Page)

Proxmox에는 설치 과정에서 설정한 IP 주소로 접속할 수 있는 웹 GUI가 있습니다. 이 웹 GUI는 Proxmox의 관리 콘솔 역할을 해서, 거의 모든 것을 여기서 관리할 수 있습니다. 접속하기 쉽고 GUI도 비교적 깔끔해서 금방 익숙해질 것 같았습니다. 그뿐만 아니라 웹 GUI의 각 부분이 어떤 역할을 하는지 설명해 주는 자료도 정말 많습니다. 예를 들면 이 영상이 있습니다: https://www.youtube.com/watch?v=1PGRpx7xgmo
### 간단한 설치와 익숙한 환경
Proxmox는 한마디로 Debian 기반 Linux 위에 얹은 가상화 계층입니다. Ubuntu나 Linux Mint를 써 본 적이 있다면 익숙할 셸, apt, git 같은 것들을 그대로 사용할 수 있습니다.

그뿐만 아니라 다른 일부 하이퍼바이저 솔루션과 달리, 이 소프트웨어 하나만 머신에 설치하면 바로 사용할 수 있습니다. 제가 알기로 어떤 하이퍼바이저는 시스템을 관리하려면 여러 프로그램을 설치해야 합니다. 예를 들어 VM을 프로비저닝하는 소프트웨어와 VM을 관리하는 소프트웨어가 따로 있을 수 있습니다.
### 잘 정리된 문서와 활발한 커뮤니티
Proxmox는 문서화가 잘 되어 있어서, 예제가 함께 있는 경우가 많고 때로는 그림까지 곁들인 설명을 많이 찾을 수 있습니다. 게다가 문서를 볼 수 있는 방법도 여러 가지입니다:
- `https://your.proxmox.server:port/pve-docs/index.html`에서 오프라인 문서를 볼 수 있습니다
- 온라인으로 확인할 수도 있습니다: https://pve.proxmox.com/wiki/Main_Page
- 사본을 가지고 있는 편이 좋다면 [여기](https://www.proxmox.com/en/downloads/proxmox-virtual-environment/documentation)에서 다운로드할 수도 있습니다.

그리고 무엇보다 중요한 점은, Proxmox의 커뮤니티가 크고 활발하다는 것이 사용자 입장에서 정말 큰 도움이 된다는 것입니다. 하고 싶은 것이 있으면 그냥 문장으로 적고 끝에 "Proxmox"를 붙여서 구글에 검색해 보세요. 나와 같은 질문을 했던 사람이 적어도 한 명은 있을 겁니다. 인터넷의 어느 친절한 분이 도움이 될 만한 짧은 해결책이나 힌트를 이미 써 두었을 가능성도 높습니다. 운이 더 좋으면, 문제를 해결해 줄 활발히 관리되는 스크립트나 모드를 우연히 발견할 수도 있습니다.
## 요구 사항 2 해결하기: 포트 포워딩은 무섭다
저는 강의나 다른 활동 때문에 집 밖에서 작업해야 할 때가 있습니다. 하지만 그렇다고 홈랩에 접속하지 못하는 건 원하지 않았습니다. 그래서 어디서든 접속할 수 있는 방법이 필요했습니다.

가장 먼저 떠오른 것은 포트 포워딩이었습니다. Windows의 원격 접속 기능을 써 본 적이 있다면, 포트 포워딩이 그걸 동작하게 만드는 가장 쉬운 방법 중 하나라는 걸 아실 겁니다. 하지만 포트 포워딩에 대해 조사하다 보니, 안전하게 설정하는 방법보다는 포트 포워딩의 위험성을 강조하는 글과 자료가 더 많았습니다. 게다가 포트 포워딩을 제대로, 안전하게 설정하려면 해야 할 일이 많습니다(인증, 홈랩을 나머지 LAN과 격리하기 등).

다른 선택지는 Tailscale을 사용하는 것이었습니다. 제가 이해한 바로는 Tailscale은 WireGuard 프로토콜 위에 만들어졌습니다. Tailscale은 연결하려는 머신들 사이에 종단 간 암호화(end-to-end encryption)된 연결을 맺어 줍니다. 하지만 제 Tailscale 네트워크("tailnet")에 연결된 기기만 홈랩에 접속할 수 있습니다. 즉, 이미 tailnet에 들어 있는 기기 중 하나를 들고 다니거나, 그런 기기가 없을 때는 지금 쓰고 있는 기기를 tailnet에 추가해야 합니다. 그래도 노트북은 거의 항상 가지고 다니니까 큰 문제는 아니라고 판단했습니다. 그래서 Tailscale을 쓰기로 했습니다.
# Proxmox 설정 및 설치하기
<iframe width="560" height="315" src="https://www.youtube-nocookie.com/embed/lFzWDJcRsqo" title="YouTube video player" frameborder="0" allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share" referrerpolicy="strict-origin-when-cross-origin" allowfullscreen></iframe>
Proxmox를 설정할 때는 위의 YouTube 영상을 따라 했습니다. 이 영상은 VM과 LXC 컨테이너를 만드는 방법까지 알려 주기 때문에 아주 좋습니다.

다만 참고로, 2026년 11월 기준으로 영상에서 소개하는 커뮤니티 스크립트 `Proxmox VE Post Install`은 이제 `PVE Post Install`이라는 이름으로 바뀌었고, [여기](https://community-scripts.org/scripts/post-pve-install)에서 찾을 수 있습니다.
# Tailscale 설정하기
Tailscale 설정은 생각보다 훨씬 간단합니다. 자세한 공식 문서(예: https://tailscale.com/docs/how-to/quickstart)뿐만 아니라, 기기별로 Tailscale을 설정하는 방법을 설명하는 튜토리얼과 자료도 정말 많습니다. Tailscale에서는 기기 수 제한 없이, 멤버는 최대 6명까지 tailnet을 구성할 수 있기 때문에(2026년 11월 기준), 저는 휴대폰, 노트북, 미니 PC를 포함하는 tailnet을 구성했습니다.

요약하자면, 제가 해야 했던 일은 이게 전부입니다:
1. tailnet에 넣고 싶은 기기에 Tailscale 설치하기
2. Tailscale 실행하기
3. 로그인하기 (tailnet의 다른 기기에서 쓰던 것과 같은 Tailscale 계정으로)
4. tailnet에 추가하고 싶은 모든 기기에 대해 반복하기

## "Potential Security Risk Ahead" 경고 없애기
추가로 한 가지 더 설정하기로 한 것은 노트북에서 웹 GUI로 "안전한" HTTPS 연결을 만드는 것이었습니다. 건너뛰어도 되는 선택 사항이었지만, 노트북에서 웹 GUI를 열 때마다 제 브라우저에 막히는 게 거슬렸습니다.
![proxmoxWebGUIAcceptRiskContinue](_posts_en/images/proxmoxWebGUIAcceptRiskContinue.webp)
(이미지 출처 : https://www.linuxtechi.com/install-proxmox-ve-on-bare-metal/)

브라우저가 웹 GUI 접속을 막는 이유는 웹 GUI가 기본적으로 자체 서명 인증서(self-signed certificate)를 사용하기 때문입니다. 보통은 이런 웹페이지에 접속하지 못하게 막는 것이 맞습니다. 하지만 제가 하려는 일이 뭔지 스스로 잘 알고 있는데도 브라우저가 그걸 막는 것처럼 느껴져서 거슬립니다.

다행히 Tailscale 문서에는 무엇을 해야 하는지 자세히 설명해 주는 [이 가이드](https://tailscale.com/docs/integrations/proxmox#enable-https-access-to-the-proxmox-web-ui)가 있습니다. 이 단계를 따라 하면 제대로 서명된 인증서를 쉽게 설정할 수 있습니다. 아래는 제가 그 단계를 따라 하면서 겪은 과정입니다.

### 스크립트 작성하기
스크립트는 [이 가이드](https://tailscale.com/docs/integrations/proxmox#enable-https-access-to-the-proxmox-web-ui)에 있는 것을 그대로 가져왔습니다. 이 스크립트는 Tailscale에 제 미니 PC의 tailnet 이름으로 된 인증서를 요청한 다음, Proxmox가 웹 GUI에 그 인증서를 사용하도록 설정합니다. Tailscale의 JSON 출력을 읽으려면 `jq`가 필요해서 먼저 설치했습니다.

```bash
apt -y install jq
```

그리고 스크립트를 `update_cert.sh`로 저장했습니다(전체 경로: `/path/to/scripts/update_cert.sh`).

```bash
#!/bin/bash
NAME="$(tailscale status --json | jq '.Self.DNSName | .[:-1]' -r)"
tailscale cert "${NAME}"
pvenode cert set "${NAME}.crt" "${NAME}.key" --force --restart
```

하지만 처음 이 스크립트를 실행했을 때 다음과 같은 에러가 났습니다:
![tailscale_getting_tls_cert_failed](_posts_en/images/tailscale_getting_tls_cert_failed.png)
에러 메시지대로, 제 Tailscale 계정은 아직 TLS 인증서를 받을 수 없는 상태였습니다. 먼저 tailnet에서 HTTPS 인증서를 켜야 합니다:
1. https://console.tailscale.com/admin/dns 열기 (또는 관리 콘솔 -> Network -> DNS)
2. "HTTPS Certificates" 항목에서 `Enable HTTPS...` 버튼 누르기

![tailscale_enable_https](_posts_en/images/tailscale_enable_https.png)

설정을 간단히 고치고 나니 모든 것이 원하는 대로 동작했습니다.
![tailscale_getting_tls_cert_worked](_posts_en/images/tailscale_getting_tls_cert_worked.png)

이번에는 스크립트가 인증서와 키를 파일로 저장하고, 이를 Proxmox의 인증서로 설정한 뒤 `pveproxy`를 재시작했습니다. 인증서는 tailnet 이름에 대해 발급된 것이기 때문에, IP 주소가 아니라 그 이름(`https://<name>.<your-tailnet>.ts.net:8006`)으로 웹 GUI를 열어야만 경고가 사라집니다.

인증서는 일정 기간이 지나면 만료되기 때문에(Tailscale의 인증서는 Let's Encrypt에서 발급되며, 2026년 11월 기준 유효 기간은 90일입니다), 스크립트가 알아서 실행되도록 하고 싶었습니다. 가이드에서는 cron 작업을 쓰라고 제안합니다. 먼저 스크립트에 실행 권한을 주고, crontab을 엽니다:
```bash
chmod +x /path/to/script/update_cert.sh
crontab -e
```
`crontab -e`를 처음 사용한다면 에디터를 고르라고 물어봅니다. 저는 Vim을 추천합니다.

그다음 스크립트를 12시간마다(00:00과 12:00에) 실행하는 다음 줄을 추가합니다:
```text
0 */12 * * * /path/to/scripts/update_cert.sh
```
- `--restart` 옵션 때문에 실행할 때마다 `pveproxy`가 재시작되므로, 하루에 두 번 웹 GUI 연결이 잠깐 끊길 수 있습니다.
- cron은 root의 홈 폴더에서 스크립트를 실행하기 때문에, 인증서 파일이 `/path/to/scripts/`가 아니라 `/root`에 생성된다는 점에 유의하세요.

# 다음 이야기는... 2편에서
현재 구성은 요구 사항을 충족하고 있어서 꽤 만족스럽습니다. 정확히 어떻게 구성하고 싶은지 정하기 위해 여러 선택지를 살펴보고 구글링도 정말 많이 해야 했습니다. 덕분에 다양한 기술을 살펴볼 수 있었고, 네트워킹과 가상화의 기초를 가볍게 복습할 기회도 얻었습니다. 조사 과정은 힘들었지만, 지금까지의 실제 작업은 예상보다 훨씬 쉬웠습니다. 제 경험이 어떤 식으로든 여러분께 도움이 되었기를 바랍니다.

마무리하기 전에 추가하고 싶은 게 하나 더 있었습니다. CPU 온도를 확인할 수 있게 하고 싶었습니다. 하지만 그 과정은 별도의 글로 다루는 게 좋겠다고 생각했습니다.
# 참고 자료
- https://tailscale.com/docs/how-to/quickstart
- https://tailscale.com/docs/install/linux
- https://tailscale.com/docs/integrations/proxmox#enable-https-access-to-the-proxmox-web-ui
- https://www.youtube.com/watch?v=lFzWDJcRsqo
- https://www.youtube.com/watch?v=1PGRpx7xgmo
