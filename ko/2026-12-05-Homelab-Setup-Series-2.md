---
layout: post
date: 2026-12-07
series: Setting up My Homelab
tags:
  - homelab
  - proxmox
  - monitoring
  - debugging
  - open_source_contribution
title: "내 홈랩 구축하기 2편: 간단한 하드웨어 관측성으로 초기 홈랩 구성 다듬기"
lang: ko
---
# 들어가며
1편에서는 Proxmox를 설정하고 tailnet을 구성했습니다. 이 구성은 제가 필요한 일을 해 주고, 지금까지 꽤 잘 동작하고 있습니다. 하지만 이 구성으로는 홈랩 안에 있는 머신(또는 노드)들의 현재 상태를 알 수 없습니다. Proxmox의 Summary 탭은 리소스 사용량은 보여 주지만, 노드의 물리적인 상태는 보여 주지 않습니다. 그래서 각 노드가 얼마나 건강한지(현재는 제 미니 PC 하나뿐이지만) 대략적으로 파악하기 위해, 하드웨어 온도를 볼 수 있는 방법을 추가하기로 했습니다.
# 노드 Summary 탭에 하드웨어 정보 추가하기
제가 가장 관심 있었던 것은 CPU 온도였습니다. 조금 구글링해 보니 하드웨어를 모니터링하는 멋진 오픈 소스 프로젝트를 찾을 수 있었습니다(https://github.com/Meliox/PVE-mods). 정확히 말하면 이 패키지는 GUI 개선 모드 모음에 더 가깝습니다. 그중 한 모드는 CPU와 스토리지의 온도 상태, 팬 속도 같은 하드웨어 지표를 GUI에서 노드의 `Summary` 탭에 추가해 줍니다. 표시되는 지표는 `lm-sensors`의 출력을 기반으로 하기 때문에, 하드웨어가 지원한다면 RAM이나 GPU의 온도 상태까지 볼 수 있다고 합니다. 아쉽게도 제 미니 PC에는 그런 데이터를 가져오는 데 필요한 하드웨어가 없었습니다.
## 트러블슈팅
이걸 설치하고 실행하는 건 Tailscale이나 Proxmox를 설정하는 것만큼 쉽지 않았습니다.
### 온도는 어디로 간 거지??
패키지를 설치하자마자 [README](https://github.com/Meliox/PVE-mods#install)를 따라 가장 원했던 모드인 `node_info`를 켜 보았습니다. 그런데 모든 단계를 따라 하고, 브라우저 캐시를 지우고, 강력 새로고침까지 했는데도 계속 이 화면만 보였습니다.
![pveModSettingNotWorking](_posts_en/images/pveModSettingNotWorking.png)
### 단서 찾기
가장 먼저 한 일은 패키지를 설치할 때나 `pve-mods-configure`를 실행할 때 터미널에서 놓쳤을지도 모르는 에러 출력을 찾아보는 것이었습니다. `pve-mods-configure` 출력을 위로 스크롤해 보니 이런 것이 있었습니다:
![pveModSettingNotWorkingIThinkThisIsWhy](_posts_en/images/pveModSettingNotWorkingIThinkThisIsWhy.png)

텍스트로 옮기면 다음과 같습니다:
```text
=== Node Info Configuration ===
[info] lm-sensors is installed.
malformed UTF-8 character in JSON string, at character offset 1369 (before "\x{fffd}C",\n       ...") at -e line 2, <STDIN> chunk 1.
[warning] Could not detect additional sysfs temperatures; continuing with lm-sensors readings.

=== Detecting CPU temperature sensors ===
[warning] No CPU temperature sensors found.
```

설정 마법사는 한 번도 중단되지 않았습니다. 그냥 에러를 출력하고는 아무 일도 없었다는 듯이 계속 진행하면서 나머지 질문을 했습니다. `sensors`를 실행하면 CPU와 NVMe 드라이브의 지표가 멀쩡히 나왔으니 "No CPU temperature sensors found"는 분명히 틀린 말이었고, 저는 이걸 더 빨리 알아챘어야 했습니다.

에러를 하나씩 뜯어보니 몇 가지 힌트를 얻을 수 있었습니다:
- `malformed UTF-8 character in JSON string`: 어떤 JSON 파서가 올바른 UTF-8이 아닌 텍스트를 받았다
- `\x{fffd}C`: 깨진 문자가 `C` 바로 앞에 있다. 단위로 섭씨를 쓰고 있으니 `°C`의 `°`인 것 같다
- `at -e line 2`: 에러는 마법사 안에 있는 Perl 원라이너(`perl -e '...'`)의 2번째 줄에서 발생한다
### 에러 메시지 따라가기
에러 바로 다음에 설정 마법사는 "continuing with lm-sensors readings"라는 경고를 출력했습니다. 그래서 소스 코드를 열어 그 메시지를 출력했을 만한 코드를 찾아봤습니다. 알고 보니 그 메시지를 출력하는 곳은 코드에서 단 한 곳뿐이었고([`src/modules/node_info/node_info.configure.sh`](https://github.com/Meliox/PVE-mods/blob/537ac27f11941e5ed4df28d8e3aa7f8b8f574665/src/modules/node_info/node_info.configure.sh#L467)의 467번째 줄), 마법사에서 `node_info`를 설정하는 부분이었습니다.

 코드의 그 부분을 보니, 이 경고는 `merge_sysfs_sensor_output` 호출의 `else` 분기였습니다. 즉, 이 함수가 실패할 때만 나타나는 경고입니다:
```bash 
# in src/modules/node_info/node_info.configure.sh, line 467, version tag v2.3.0
if mergedSensorsOutput=$(printf '%s\n' "$sanitisedSensorsOutput" | merge_sysfs_sensor_output); then
    sanitisedSensorsOutput="$mergedSensorsOutput"
else
    warn "Could not detect additional sysfs temperatures; continuing with lm-sensors readings."
fi
```

`merge_sysfs_sensor_output`은 센서 데이터를 표준 입력에서 JSON으로 받아 디코딩합니다([109-111번째 줄](https://github.com/Meliox/PVE-mods/blob/537ac27f11941e5ed4df28d8e3aa7f8b8f574665/src/modules/node_info/node_info.configure.sh#L109-L111)). 저는 이 함수에서 에러가 났다고 의심했습니다.
```bash
merge_sysfs_sensor_output() {
    perl -MJSON -MPVE::PVEMods::Collector::SysfsSensors=merge_sysfs_temperatures -0777 -e '
        my $sensors = decode_json(<STDIN>);
```
이 함수가 읽고 있던 데이터가 이미 깨져 있었을 가능성이 아주 높았기 때문에, 입력이 어디서 오는지 확인했습니다. 입력은 `sanitize_sensors_output`이라는 다른 함수의 출력이었는데, 이 함수는 JSON을 디코딩한 다음 다시 텍스트로 인코딩합니다. 이 함수의 디코딩 단계는 분명히 성공했습니다. 만약 실패했다면 함수는 원래의 올바른 텍스트를 그대로 넘겼을 것이고, `merge_sysfs_sensor_output`도 실패하지 않았을 것입니다.
### 가능한 해결책 찾기
그래서 "perl json utf"로 구글링했고, 똑같은 에러 메시지 `malformed UTF-8 character in JSON string`에 관한 [이 Stack Overflow 답변](https://stackoverflow.com/questions/10708297/perl-convert-a-string-to-utf-8-for-json-decode)을 찾았습니다. 답변에 따르면 `decode_json`은 UTF-8 바이트를 기대하는데, 텍스트에 이미 디코딩된 문자가 들어 있으면 깨진다고 합니다. Stack Overflow 답변에서 보여 준 것처럼, 해결 방법은 `JSON->new->utf8`로 텍스트를 UTF-8로 인코딩하는 것입니다.

같은 아이디어를 `sanitize_sensors_output`의 인코딩 단계에 적용하면, [30번째 줄](https://github.com/Meliox/PVE-mods/blob/537ac27f11941e5ed4df28d8e3aa7f8b8f574665/src/modules/node_info/node_info.configure.sh#L30)에 `->utf8`을 추가하면 됩니다:
```perl
print JSON::PP->new->pretty->encode($data);        # before
print JSON::PP->new->utf8->pretty->encode($data);  # after
```

이게 중요한 이유는 `°`가 UTF-8에서 2바이트(`c2 b0`)를 차지하기 때문입니다. `->utf8`이 없으면 `b0` 1바이트로만 출력되는데, 이는 올바른 UTF-8이 아니므로 다음 `decode_json`이 실패합니다.

### 빠른 검증과 PoC
이게 정말 문제를 해결하는지 확인하려고, 그 한 줄을 바로 수정하고 마법사를 다시 실행했습니다. 놀랍게도 한 번에 예상대로 동작했습니다! 이번에는 센서가 감지되었고, Summary 탭에 온도가 표시되었습니다. 그래서 해당 저장소에 이 문제에 대한 GitHub 이슈를 올리기로 했습니다.

하지만 그 전에, 제가 찾은 버그가 실제로 있다는 것을 보여 줄 방법과 제 수정이 효과가 있다는 확실한 증거가 있으면 좋겠다고 생각했습니다. 그러면 제 주장을 전달하기도 좋고, 메인테이너가 제 수정에 동의하지 않더라도 적어도 좋은 출발점은 될 것 같았습니다. 그래서 Claude에게 간단한 PoC를 만들어 달라고 했습니다. 이 스크립트는 마법사의 함수들을 제 실제 `sensors -J` 출력으로 실행한 다음, `->utf8`을 추가해서 다시 실행하는 확인용 스크립트입니다(root로 실행하세요):
```bash
F=/usr/lib/pve-mods/configure.d/node_info.sh
unit() { LC_ALL=C grep -a -m1 -o '"unit" *: *"[^"]*C"' | od -An -tx1; }

echo "== 0. versions";  dpkg-query -W -f='pve-mods ${Version}\n' pve-mods; sensors -v
echo "== 1. locale";    locale | grep -E '^(LANG|LC_ALL)='
raw=$(sensors -J 2>/dev/null)
echo "== 2. unit bytes from sensors -J"
printf '%s\n' "$raw" | unit

source "$F"
san=$(sanitize_sensors_output "$raw")
echo "== 3. after sanitize_sensors_output"
printf '%s\n' "$san" | unit
echo "== 4. merge_sysfs_sensor_output"
printf '%s\n' "$san" | merge_sysfs_sensor_output >/dev/null && echo "merge OK"
echo "== 5. detect_sensor_counts"
printf '%s\n' "$san" | detect_sensor_counts || echo "detect_sensor_counts FAILED"

eval "$(declare -f sanitize_sensors_output | sed -e '1s/sanitize_sensors_output/sanitize_fixed/' \
    -e 's/JSON::PP->new->pretty/JSON::PP->new->utf8->pretty/')"
echo "== 6. same steps with JSON::PP->new->utf8->pretty"
fixed=$(sanitize_fixed "$raw")
printf '%s\n' "$fixed" | unit
printf '%s\n' "$fixed" | merge_sysfs_sensor_output >/dev/null && echo "merge OK"
printf '%s\n' "$fixed" | detect_sensor_counts || echo "detect_sensor_counts FAILED"
```

그리고 제 머신에서의 출력은 다음과 같습니다:
```text
== 2. unit bytes from sensors -J
 22 75 6e 69 74 22 3a 22 c2 b0 43 22 0a ...
== 3. after sanitize_sensors_output
 22 75 6e 69 74 22 20 3a 20 22 b0 43 22 0a
== 4. merge_sysfs_sensor_output
malformed UTF-8 character in JSON string, at character offset 1054 (before "\x{fffd}C"\n        ...") at -e line 2, <STDIN> chunk 1.
== 5. detect_sensor_counts
malformed UTF-8 character in JSON string, at character offset 1054 (before "\x{b0}C"\x{a}       ...") at -e line 5.
detect_sensor_counts FAILED
== 6. same steps with JSON::PP->new->utf8->pretty
 22 75 6e 69 74 22 20 3a 20 22 c2 b0 43 22 0a
merge OK
1	0	0	1	1	1	coretemp-isa-0000	-	-	nvme-pci-0100	acpitz-acpi-0	asus-isa-000a/fan1
```

4단계와 5단계에서는 마법사와 같은 에러가 발생하고, `->utf8`을 추가한 6단계는 정상적으로 동작합니다. (마지막 줄은 CPU, RAM, HDD, NVMe, 기타, 팬 센서가 각각 몇 개 발견되었는지와 그 이름들을 보여 줍니다.)

### 버그 리포트 작성하기
GitHub에 이 버그를 리포트했습니다([이슈 #513](https://github.com/Meliox/PVE-mods/issues/513)). 이슈에서는 이 버그를 만들었을 가능성이 높은 PR인 [PR #475](https://github.com/Meliox/PVE-mods/pull/475)도 함께 짚었는데, 이 PR은 `python3 -m json.tool`을 Perl의 `JSON::PP`로 바꾼 PR이었습니다.

메인테이너는 한 시간도 안 되어 답장을 주었고, 제가 제안한 수정이 [PR #514](https://github.com/Meliox/PVE-mods/pull/514)에서 그대로 머지되었습니다. 이슈는 같은 날 닫혔고, 수정 사항은 [v2.3.1](https://github.com/Meliox/PVE-mods/releases/tag/v2.3.1)에 포함되었습니다.

 이 수정은 이미 릴리스되었으니, pve-mods 2.3.0을 쓰면서 같은 문제를 겪으셨다면 업그레이드만 하면 문제가 해결됩니다.
## 최종 결과
![proxmoxWebGUIAfterMod](_posts_en/images/proxmoxWebGUIAfterMod.png)
# 예상치 못했지만 재미있었던 샛길
이 홈랩을 구축하는 건 저에게 일련의 퍼즐 같았습니다. 원하는 게 뭔지는 알았지만, 무엇을 쓰고 어떻게 그걸 이룰 수 있을지 알아내는 건 이상하리만큼 구글링이 많이 필요한 일이었습니다. 물론 Claude나 다른 AI에게 대신 해 달라고 할 수도 있었지만, 시간을 들여 직접 장단점을 비교해 보면서 뭔가를 배우고 싶었습니다.

하지만 다른 사람의 프로젝트를 디버깅하는 건 계획에 없던 일이었습니다. 무엇이 잘못됐고 왜 그런 일이 일어나는지 알아내는 과정은 재미있었습니다. 다른 사람의 코드베이스에서 하는 디버깅이었기 때문에, 저에게 필요했던 좋은 디버깅 연습이 되었습니다. 이번 경험은 문제의 범위를 좁히는 것이 얼마나 중요한지에 대해서도 좋은 교훈을 주었습니다. 솔직히 구글 검색창에 중요한 키워드 몇 개를 나열한 것만으로 해결책을 바로 찾게 될 줄은 전혀 몰랐습니다. 운이 좋았던 걸 수도 있지만, 에러 메시지를 그대로 복사해 붙여 넣는 대신 상황을 설명하는 데 필요한 키워드를 알아내서 해결책을 찾으니 더 좋은 결과를 얻을 수 있었습니다. AI와 함께 디버깅할 때는 이게 얼마나 효과적일지 상상이 안 될 정도입니다. "fix pls" 대신 더 의미 있는 맥락을 줄 수 있고, 예측 가능한 변경을 얻을 수 있을 테니까요.

앞으로도 필요에 따라 홈랩을 계속 업그레이드할 계획입니다. 다음 단계로는 미니 PC의 리소스 사용량과 높은 온도에 대한 Discord 알림을 추가해 보고 싶습니다. 지금은 홈랩에서 돌아가는 게 아무것도 없어서 당장 필요한 일은 아닙니다. 하지만 이 홈랩에서 뭔가를 호스팅하게 되면, 아마 그때 이 기능을 추가해 볼 것 같습니다. 여기서 새로운 것들을 빨리 시도해 보고 싶습니다. 해 보고 싶은 게 정말 많습니다.

# 참고 자료
- https://github.com/Meliox/PVE-mods
- https://stackoverflow.com/questions/10708297/perl-convert-a-string-to-utf-8-for-json-decode
