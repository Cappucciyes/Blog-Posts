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
title: "Setting up My Homelab Part 2: Tidying Up My Initial Homelab Setup with Simple Hardware Observability"
description: "pve-mods 2.3.0 shows no CPU temperatures in Proxmox when a Perl encoding bug breaks its sensor JSON. How I traced it, and the fix in 2.3.1."
lang: en
---
# Preface
In [Part 1](https://cappucciyes.github.io/blog/Homelab-Setup-Series-1) , we set up Proxmox and formed a tailnet. This setup does what I need and it works quite well so far. However, this setup doesn't tell us the current state of the machines (or nodes) within the homelab. Proxmox's Summary tab describes the resource usage, but not the physical state of the node. So to get a rough idea of how healthy each node is (currently there's only one, my mini PC), I decided to add a way to see the temperature of the hardware.
# Adding hardware information in Node Summary tab
The thing that I was most interested in was the temperature of my CPU. With a little bit of googling, I was able to find a cool open source project that monitors the hardware (https://github.com/Meliox/PVE-mods). To be precise, this package is more like a collection of GUI enhancement mods. One of the mods in it adds hardware metrics like the thermal state of the CPU and storage, and fan speed to the `Summary` tab of your node in the GUI. The metrics shown are based on the output of `lm-sensors`, so it turns out if the hardware supports it, we can even see the thermal state of RAM or GPU. Unfortunately, my mini PC didn't have the necessary hardware to retrieve such data. 
## Troubleshooting
Installing and running this wasn't as easy as setting up Tailscale or Proxmox.
### Where Did My Temperatures Go??
Right after I installed the package, I followed the [README](https://github.com/Meliox/PVE-mods#install) and tried turning on the mod that I wanted the most, `node_info`. Even after I followed all of the steps, cleared the browser cache, and did a hard refresh, I was just stuck with this screen.
![pveModSettingNotWorking](_posts/images/pveModSettingNotWorking.png)
### Looking for some signs
The first thing I did was look for any error output I might have missed in the terminal, either while installing the package or while running `pve-mods-configure`. When I scrolled back up the `pve-mods-configure` output, I found this:
![pveModSettingNotWorkingIThinkThisIsWhy](_posts/images/pveModSettingNotWorkingIThinkThisIsWhy.png)

Here it is as text:
```text
=== Node Info Configuration ===
[info] lm-sensors is installed.
malformed UTF-8 character in JSON string, at character offset 1369 (before "\x{fffd}C",\n       ...") at -e line 2, <STDIN> chunk 1.
[warning] Could not detect additional sysfs temperatures; continuing with lm-sensors readings.

=== Detecting CPU temperature sensors ===
[warning] No CPU temperature sensors found.
```

The setup wizard never crashed. It just printed the error, then kept going and asked the rest of its questions as if nothing happened. I should have realized it sooner since "No CPU temperature sensors found" was clearly wrong, since running `sensors` showed metrics for my CPU and my NVMe drive just fine.

Reading the error piece by piece gave me a few hints:
- `malformed UTF-8 character in JSON string`: some JSON parser got text that isn't valid UTF-8
- `\x{fffd}C`: the broken character sits right before a `C`. Since I am using Celsius as the unit, I assume it's the `°` in `°C`
- `at -e line 2`: the error comes from a Perl one-liner (`perl -e '...'`) inside the wizard, on its 2nd line
### Following the error message 
Right after the error, the setup wizard printed a warning: "continuing with lm-sensors readings". So I checked the source code and searched for the code that could have printed that message. It turns out only one place in the code prints it (line 467 of [`src/modules/node_info/node_info.configure.sh`](https://github.com/Meliox/PVE-mods/blob/537ac27f11941e5ed4df28d8e3aa7f8b8f574665/src/modules/node_info/node_info.configure.sh#L467)), the part of the wizard that sets up `node_info`. 

 In that part of the code, the warning turned out to be the `else` branch of a call to `merge_sysfs_sensor_output`, so it only shows up when that function fails:
```bash 
# in src/modules/node_info/node_info.configure.sh, line 467, version tag v2.3.0
if mergedSensorsOutput=$(printf '%s\n' "$sanitisedSensorsOutput" | merge_sysfs_sensor_output); then
    sanitisedSensorsOutput="$mergedSensorsOutput"
else
    warn "Could not detect additional sysfs temperatures; continuing with lm-sensors readings."
fi
```

`merge_sysfs_sensor_output` takes the sensor data as JSON from standard input and decodes it ([lines 109-111](https://github.com/Meliox/PVE-mods/blob/537ac27f11941e5ed4df28d8e3aa7f8b8f574665/src/modules/node_info/node_info.configure.sh#L109-L111)). I suspected this was the function where the error happened.
```bash
merge_sysfs_sensor_output() {
    perl -MJSON -MPVE::PVEMods::Collector::SysfsSensors=merge_sysfs_temperatures -0777 -e '
        my $sensors = decode_json(<STDIN>);
```
It was very likely that whatever it was reading was already broken, so I checked where its input came from. The input is the output of another function called `sanitize_sensors_output`, which decodes the JSON and then encodes it back into text. Its decoding step clearly worked. If it had failed, the function would have passed the original, valid text through, and `merge_sysfs_sensor_output` wouldn't have failed.
### Finding Possible Solution
So I googled "perl json utf" and found [this Stack Overflow answer](https://stackoverflow.com/questions/10708297/perl-convert-a-string-to-utf-8-for-json-decode) about the exact same error message, `malformed UTF-8 character in JSON string`. The answer explains that `decode_json` expects UTF-8 bytes, and breaks when the text holds already-decoded characters instead. As demonstrated in the Stack Overflow answer, the fix is to encode the text to UTF-8 via `JSON->new->utf8`.

Applying the same idea to the encoding step in `sanitize_sensors_output` means adding `->utf8` on [line 30](https://github.com/Meliox/PVE-mods/blob/537ac27f11941e5ed4df28d8e3aa7f8b8f574665/src/modules/node_info/node_info.configure.sh#L30):
```perl
print JSON::PP->new->pretty->encode($data);        # before
print JSON::PP->new->utf8->pretty->encode($data);  # after
```

This matters because `°` takes 2 bytes in UTF-8 (`c2 b0`). Without `->utf8`, it comes out as a single `b0` byte, which isn't valid UTF-8, so the next `decode_json` fails.

### Quick Validation and PoC
To make sure this really solves the problem, I quickly added that single line of change and re-ran the wizard. Surprisingly it worked as expected on the first try! This time the sensors got detected, and the temperatures showed up in the Summary tab. So I decided to make a GitHub issue about this on its repo.

But before that, I thought it would be nice to have some way to show that the bug I found was real, and tangible proof that my fix would work. I thought it would be a good way to get my point across, and if the maintainer disagreed with my fix, at least it would be a good starting point. So I asked Claude to make a quick PoC. It's a check script that runs the wizard's own functions on my real `sensors -J` output, then runs them again with `->utf8` added (run it as root):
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

And here's the output on my machine:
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

Steps 4 and 5 hit the same error as the wizard, and step 6, with `->utf8` added, works. (The last line shows how many CPU, RAM, HDD, NVMe, other and fan sensors were found, followed by their names.)

### Making the bug report
I reported it on GitHub ([issue #513](https://github.com/Meliox/PVE-mods/issues/513)). In the issue, I also pointed out the PR that likely introduced this bug, [PR #475](https://github.com/Meliox/PVE-mods/pull/475), which replaced `python3 -m json.tool` with Perl's `JSON::PP`.

The maintainer replied within an hour, and the fix I suggested got merged as-is in [PR #514](https://github.com/Meliox/PVE-mods/pull/514). The issue was closed the same day, and the fix was included in [v2.3.1](https://github.com/Meliox/PVE-mods/releases/tag/v2.3.1).

 The fix has been released since then, so if you're on pve-mods 2.3.0 and had the same issue, just upgrade it and the problem will go away.
## The Final Result 
![proxmoxWebGUIAfterMod](_posts/images/proxmoxWebGUIAfterMod.png)
# An Unexpected but Fun Detour
Setting up this homelab was like a series of puzzles for me. I knew what I wanted, but figuring out what to use and how I can achieve this was a weirdly googling-intensive job. Sure, I could've asked Claude or other AI to do this for me, but I wanted to take my time and compare the pros and cons by myself and learn something. 

But debugging someone else's project was not part of the plan. It was fun finding out what was wrong and why it was happening. It was a good debugging exercise I needed because this was debugging on someone else's codebase. This experience also taught me a good lesson on the importance of narrowing down your problem. I honestly never expected to find the solution right away just by having a few important keywords aligned in the Google search bar. This could have been a lucky shot, but simply figuring out the necessary keywords explaining the situation to find the solution instead of just copying and pasting the error message gave me a better result. I can't imagine how effective this will be if I debug with AI; instead of "fix pls", I can give more meaningful context and get predictable changes. 

I am planning to keep upgrading my homelab as needed. For the next step, I want to try adding Discord alerts about my mini PC's resource usage and high temperature. It is not something I need to do now since I have nothing running on my homelab. But when I host something on this homelab, maybe that is when I will try adding that feature. I can't wait to try new things here. I have so many things I want to try out.

# References
- https://github.com/Meliox/PVE-mods
- https://stackoverflow.com/questions/10708297/perl-convert-a-string-to-utf-8-for-json-decode