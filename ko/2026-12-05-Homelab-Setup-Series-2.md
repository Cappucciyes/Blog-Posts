---
layout: post
date: 2026-12-20
series: 홈랩 구축기
tags:
  - homelab
  - proxmox
  - monitoring
  - debugging
  - open_source_contribution
title: "홈랩 구축기 2편: 간단한 하드웨어 관측성으로 초기 세팅 다듬기"
description: "pve-mods 2.3.0이 Proxmox에 CPU 온도를 못 띄운 원인은 센서 JSON의 인코딩 버그였습니다. 추적 과정과 2.3.1에 반영된 수정입니다."
lang: ko
---
# 들어가며
1편에서는 Proxmox를 세팅하고 tailnet을 만들었습니다. 그때 만들었던 구성으로는 필요한 건 다 할 수 있었고, 꽤 잘 돌아가고 있었습니다. 하지만 이 구성으로는 홈랩 으로 사용되고 있는 컴퓨터(또는 노드)의 현재 상태를 알 수 없습니다. Proxmox의 Summary 탭은 리소스 사용량은 보여 주지만, 노드의 물리적인 상태는 보여 주지 않습니다. 그래서 각 노드가 잘 켜져있는지 (비록 지금은 제 미니 PC 한 대 밖에 없긴 하지만) 대략적으로라도 알 수 있으면 좋을 것 같아 하드웨어 온도를 볼 수 있는 방법을 추가하기로 했습니다.

# 노드 Summary 탭에 하드웨어 정보 추가하기
가장 궁금했던 건 CPU 온도였습니다. 조금 구글링해 보니 하드웨어를 모니터링해 주는 괜찮은 오픈 소스 프로젝트가 있었습니다(https://github.com/Meliox/PVE-mods). 정확히 말하면 이 패키지는 GUI를 개선해 주는 모드 모음에 가깝습니다. 그중 한 모드가 CPU와 스토리지 온도, 팬 속도 같은 하드웨어 지표를 GUI의 노드 `Summary` 탭에 추가해 줍니다. 보여 주는 지표는 `lm-sensors` 출력을 기반으로 해서, 하드웨어가 지원한다면 RAM이나 GPU 온도까지 볼 수 있다고 합니다. 아쉽게도 제 미니 PC에는 그런 데이터를 가져오는 데 필요한 하드웨어가 없었습니다.

## 트러블슈팅
해당 프로젝트를 제 홈랩에 적용 시키는 건 Tailscale이나 Proxmox 세팅하는 것 만큼 간단하진 않았습니다.

### 안 보이는 온도 정보
패키지를 설치하고 바로 [README](https://github.com/Meliox/PVE-mods#install)를 따라 가장 원했던 `node_info` 모드를 켜 봤습니다. 그런데 모든 단계를 따라 하고, 브라우저 캐시도 지우고, 강력 새로고침까지 했는데도 계속 이 화면만 나왔습니다.
![pveModSettingNotWorking](_posts/images/pveModSettingNotWorking.png)

### 단서 찾기
제일 먼저 패키지를 설치할 때, 또는 `pve-mods-configure`를 실행할 때 터미널에서 놓친 에러 출력이 없는지 찾아봤습니다. `pve-mods-configure` 출력을 위로 올려 보니 이런 게 있었습니다:
![pveModSettingNotWorkingIThinkThisIsWhy](_posts/images/pveModSettingNotWorkingIThinkThisIsWhy.png)

텍스트는 다음과 같습니다. 
```text
=== Node Info Configuration ===
[info] lm-sensors is installed.
malformed UTF-8 character in JSON string, at character offset 1369 (before "\x{fffd}C",\n       ...") at -e line 2, <STDIN> chunk 1.
[warning] Could not detect additional sysfs temperatures; continuing with lm-sensors readings.

=== Detecting CPU temperature sensors ===
[warning] No CPU temperature sensors found.
```

해당 에러 메세지가 출력되었어도 `pve-mods-configure`로 실행되는 마법사는 계속 실행되었습니다. `sensors`(`lm-sensors` 페키지의 명령어. 모든 센서 칩이 감지하는 현제  값들을 출력해줍니다.)를 실행하면 CPU와 NVMe 드라이브 지표가 멀쩡히 나왔으니 아래 "No CPU temperature sensors found"라는 경고 메세지도 어색하다는 것을 알 수 있었습니다.

에러를 하나씩 뜯어보니 몇 가지 힌트가 보였습니다:
- `malformed UTF-8 character in JSON string`: 어떤 JSON 파서가 올바른 UTF-8이 아닌 텍스트를 받았다
- `\x{fffd}C`: 깨진 문자가 `C` 바로 앞에 있다. 단위로 섭씨를 쓰고 있으니 `°C`의 `°`인 것 같다
- `at -e line 2`: 에러는 마법사 안의 Perl 원라이너(`perl -e '...'`) 2번째 줄에서 났다

### 에러 메시지 따라가기
에러 바로 뒤에 설정 마법사가 "continuing with lm-sensors readings"라는 경고를 출력했습니다. 그래서 소스 코드에서 이 메시지를 출력할 만한 코드를 찾아봤습니다. 알고 보니 이 메시지를 출력하는 곳은 딱 한 군데였고([`src/modules/node_info/node_info.configure.sh`](https://github.com/Meliox/PVE-mods/blob/537ac27f11941e5ed4df28d8e3aa7f8b8f574665/src/modules/node_info/node_info.configure.sh#L467) 467번째 줄), 마법사에서 `node_info`를 설정하는 부분이었습니다.

 해당 코드를 보니 이 경고는 `merge_sysfs_sensor_output` 호출의 `else` 분기라서, 이 함수가 실패할 때만 나타납니다:
```bash 
# in src/modules/node_info/node_info.configure.sh, line 467, version tag v2.3.0
if mergedSensorsOutput=$(printf '%s\n' "$sanitisedSensorsOutput" | merge_sysfs_sensor_output); then
    sanitisedSensorsOutput="$mergedSensorsOutput"
else
    warn "Could not detect additional sysfs temperatures; continuing with lm-sensors readings."
fi
```

`merge_sysfs_sensor_output`은 표준 입력으로 센서 데이터를 JSON으로 받아서 디코딩합니다([109-111번째 줄](https://github.com/Meliox/PVE-mods/blob/537ac27f11941e5ed4df28d8e3aa7f8b8f574665/src/modules/node_info/node_info.configure.sh#L109-L111)). 에러가 난 곳이 이 함수라고 의심했습니다.
```bash
merge_sysfs_sensor_output() {
    perl -MJSON -MPVE::PVEMods::Collector::SysfsSensors=merge_sysfs_temperatures -0777 -e '
        my $sensors = decode_json(<STDIN>);
```
이 함수가 읽는 데이터가 이미 깨져 있었을 가능성이 아주 높아 보여서, 입력이 어디서 오는지 확인했습니다. 입력은 `sanitize_sensors_output`이라는 다른 함수의 출력인데, 이 함수는 JSON을 디코딩했다가 다시 텍스트로 인코딩합니다. 이 함수의 디코딩 단계는 분명히 성공했습니다. 실패했다면 원래의 올바른 텍스트를 그대로 넘겼을 것이고, 그러면 `merge_sysfs_sensor_output`도 실패하지 않았을 겁니다.
    
### 해결 방법 찾아보기
그래서 "perl json utf"로 구글링해보았습니다.  똑같은 에러 메시지 `malformed UTF-8 character in JSON string`에 대한 [이 Stack Overflow 답변](https://stackoverflow.com/questions/10708297/perl-convert-a-string-to-utf-8-for-json-decode)을 찾았습니다. 답변에 따르면 `decode_json`은 UTF-8 바이트를 받아야하지만 텍스트에 이미 디코딩된 문자가 들어 있으면 깨집니다. Stack Overflow 답변에서 보여 준 대로, 해결 방법은 `JSON->new->utf8`로 텍스트를 UTF-8로 인코딩하는 것입니다.

같은 방법을 `sanitize_sensors_output`의 인코딩 단계에 적용하면, [30번째 줄](https://github.com/Meliox/PVE-mods/blob/537ac27f11941e5ed4df28d8e3aa7f8b8f574665/src/modules/node_info/node_info.configure.sh#L30)에 `->utf8`을 추가하면 됩니다:
```perl
print JSON::PP->new->pretty->encode($data);        # before
print JSON::PP->new->utf8->pretty->encode($data);  # after
```

`->utf8`이 필요한 이유는 `°` 때문입니다. `°`는 UTF-8에서 2바이트(`c2 b0`)인데, `->utf8`이 없으면 `b0` 1바이트만 출력됩니다. 이건 올바른 UTF-8이 아니라서 다음 `decode_json`이 실패합니다.

### 빠른 검증과 PoC
정말 이걸로 해결되는지 확인하려고, 그 한 줄만 바로 고치고 마법사를 다시 실행했습니다. 다행이도 한 번에 잘 실행 되더라고요. 이번에는 센서가 감지됐고, Summary 탭에 하드웨어의 온도 정보가 나왔습니다. 그래서 이 문제를 저장소에 GitHub 이슈로 올리기로 했습니다.

하지만 그 전에, 제가 찾은 버그가 진짜라는 것과 제가 제시한 수정 사항이 효과가 있다는 확실한 증거가 있으면 좋겠다고 생각했습니다. 그러면 제 주장을 전달하기도 쉽고, 메인테이너가 제 수정에 동의하지 않더라도 적어도 좋은 출발점은 될 테니까요. 그래서 Claude에게 간단한 PoC를 만들어 달라고 했습니다. 마법사의 함수들을 제 실제 `sensors -J` 출력으로 돌려 보고, `->utf8`을 추가한 버전으로 한 번 더 돌려 보는 확인용 스크립트입니다(root로 실행하세요):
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

제 머신에서 나온 출력은 이렇습니다:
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

4, 5단계에서는 마법사와 같은 에러가 나고, `->utf8`을 추가한 6단계는 잘 동작합니다. (마지막 줄은 CPU, RAM, HDD, NVMe, 기타, 팬 센서가 각각 몇 개 발견됐는지와 그 이름을 보여 줍니다.)

### 버그 리포트 작성
GitHub에 버그를 리포트했습니다([이슈 #513](https://github.com/Meliox/PVE-mods/issues/513)). 이슈에서는 이 버그를 만들었을 가능성이 높은 PR, [PR #475](https://github.com/Meliox/PVE-mods/pull/475)도 함께 짚었습니다. `python3 -m json.tool`을 Perl의 `JSON::PP`로 바꾼 PR입니다.

메인테이너가 한 시간도 안 돼서 답변을 줬고, 제가 제안한 수정이 [PR #514](https://github.com/Meliox/PVE-mods/pull/514)에서 그대로 머지됐습니다. 이슈는 그날 바로 닫혔고, 수정 사항은 [v2.3.1](https://github.com/Meliox/PVE-mods/releases/tag/v2.3.1)에 포함됐습니다.

 이 수정은 이미 릴리스됐으니, pve-mods 2.3.0을 쓰다가 같은 문제를 겪었다면 업그레이드만 하면 해결됩니다.
 
## 최종 결과
![proxmoxWebGUIAfterMod](_posts/images/proxmoxWebGUIAfterMod.png)

# 예상 못 했지만 재미있었던 샛길
이번 홈랩 세팅하는 경험은 저한테 퍼즐을 연달아 푸는 것 같았습니다. 원하는 건 분명했지만, 뭘 써서 어떻게 해야 할지 알아내는 데 이상할 정도로 구글링이 많이 필요했습니다. 물론 Claude나 다른 AI에게 맡길 수도 있었지만, 시간을 들여서 직접 장단점을 비교해 보는 것을 통해 뭔가를 남는 경험이 되었습니다.

하지만 남의 프로젝트를 디버깅하는 건 계획에 없던 일이었습니다. 뭐가 잘못됐고 왜 그런 일이 생기는지 알아내는 건 재미있었습니다. 다른 사람의 코드베이스에서 하는 디버깅이라서, 제게 필요했던 좋은 디버깅 연습이 됐습니다. 이번 일로 문제의 범위를 좁히는 게 얼마나 중요한지에 대해서도 좋은 교훈을 얻었습니다. 솔직히 구글 검색창에 중요한 키워드 몇 개를 나란히 넣은 것만으로 바로 해결책을 찾을 줄은 전혀 몰랐습니다. 운이 좋았던 걸 수도 있지만, 에러 메시지를 그대로 복사해 붙여 넣는 대신 상황을 설명하는 데 필요한 키워드를 찾아서 검색하니 더 좋은 결과가 나왔습니다. AI와 같이 디버깅할 때 이게 얼마나 효과적일지 상상도 안 됩니다. "fix pls" 대신 더 의미 있는 맥락을 주고, 예측 가능한 변경을 받을 수 있을 테니까요.

앞으로도 필요할 때마다 홈랩을 계속 업그레이드할 생각입니다. 다음으로는 미니 PC의 리소스 사용량과 고온을 Discord로 알려 주는 알림을 추가해 보고 싶습니다. 지금은 홈랩에서 돌리는 게 아무것도 없어서 당장 필요한 건 아닙니다. 그래도 나중에 이 홈랩에서 뭔가를 호스팅하게 되면, 아마 그때 이 기능을 추가해 볼 것 같습니다. 여기서 새로운 것들을 해 볼 생각에 벌써 기대됩니다.

# 참고 자료
- https://github.com/Meliox/PVE-mods
- https://stackoverflow.com/questions/10708297/perl-convert-a-string-to-utf-8-for-json-decode
