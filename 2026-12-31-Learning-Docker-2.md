---
layout: post
date: 2026-12-31
series: Learning Docker
tags:
  - Docker
  - Dockerfile
title: "Learning Docker 2: CMD and ENTRYPOINT"
description: "Docker CMD vs. ENTRYPOINT: docker run arguments replace CMD but get added to ENTRYPOINT. Covers using both, repeated lines, and exec vs. shell form."
lang: en
---
# Preface
A lot of Dockerfiles end with either a `CMD` line:
```dockerfile
CMD ["node", "src/index.js"]
```
or an `ENTRYPOINT` line:
```dockerfile
ENTRYPOINT ["node", "src/index.js"]
```

According to the documentation, this is what `CMD` and `ENTRYPOINT` are supposed to do:
> ENTRYPOINT
>
> An `ENTRYPOINT` allows you to configure a container that will run as an executable.
> 
> source: [link](https://docs.docker.com/reference/dockerfile/#entrypoint), 2026-12-31

> CMD
>
> The `CMD` instruction sets the command to be executed when running a container from an image.
> 
> source: [link](https://docs.docker.com/reference/dockerfile/#cmd), 2026-12-31

Looking at the examples and the descriptions, both seem to do the same thing: run a command as soon as the container starts, usually the one that starts the application. But the documentation also describes them as two different instructions, so there has to be a difference.

This post is a collection of my understanding of how `CMD` and `ENTRYPOINT` are different, and a mental model of how I think they should be used.

# CMD
`CMD`'s description is very straightforward. The command that should run when the container starts (probably the one that runs the application) goes in `CMD`.

However, `CMD` is only a default. Whatever comes after the image name in `docker run` replaces it. Here is a simple example with the official Ubuntu image (tag: 24.04, [source](https://git.launchpad.net/cloud-images/+oci/ubuntu-base/tree/Dockerfile?h=noble-24.04)). Its Dockerfile ends with `CMD ["/bin/bash"]`:
```dockerfile
FROM scratch
ARG RELEASE
ARG LAUNCHPAD_BUILD_ARCH
LABEL org.opencontainers.image.version=$RELEASE
ADD ubuntu-*-oci-$LAUNCHPAD_BUILD_ARCH-root.tar.gz /
CMD ["/bin/bash"]
```

This is a quick demo that runs the image twice, once as it is and once with `ls /` after the image name:
```bash
docker pull ubuntu:24.04                # download the image
docker run --rm -it ubuntu:24.04        # runs /bin/bash, which opens a shell
docker run --rm -it ubuntu:24.04 ls /   # runs ls / instead, then exits
```

The first `docker run` started bash, so I would land in a shell inside the container. `root@70e93d4e232c` is the container's own prompt, and `exit` or Ctrl+D gets out of it:
![dockerCMDExampleShell](_posts/images/dockerCMDExampleShell.png)

The second one uses the same image, but `ls /` replaced `/bin/bash`, so bash never even started. Inside the container, `ls` simply starts and lists the files, then exits:
![dockerCMDExampleLs](_posts/images/dockerCMDExampleLs.png)

This makes `CMD` a good fit when people might want to run something else with the image. That's why base images like `ubuntu` use it. They can't know what people will want to run, so they only set a default.

Other things to note:
- `--rm`: removes the container when the program inside it finishes. Without it, every `docker run` leaves a stopped container behind, and they pile up in `docker ps -a`.
- `-it`: `-i` keeps the input open, and `-t` gives the container a terminal, which makes it possible to type into the shell. I expected the container to stay alive without `-it`, just with no way to type anything in. But it stops right away. Without `-i`, Docker gives bash an empty input (`/dev/null`), so bash reaches the end of its input and exits. And once the main process exits, the container stops too.

# ENTRYPOINT 
The description of `ENTRYPOINT` says the container "will run as an executable". This confused me at first. I thought every container already worked like a process or an executable, so it sounded as if a container wouldn't run like one without an `ENTRYPOINT`.

But that's not what it means. It's saying that `ENTRYPOINT` is for when you want to use the container itself like an executable, the way you'd use `ls` or `cat`.

The difference from `CMD` is in how Docker treats whatever comes after the image name. With `CMD`, it's a new command that replaces the old one. With `ENTRYPOINT`, it gets added to the end as arguments, just like passing arguments to a program in a terminal.

```dockerfile
FROM ubuntu:24.04
ENTRYPOINT ["echo", "hello from ENTRYPOINT"]
```

This is a quick demo that runs the image four times: with nothing, `bye` and `ls /` after the image name, and then with `--entrypoint`:
```bash
docker build -t entrypoint-demo .
docker run --rm entrypoint-demo                     # hello from ENTRYPOINT
docker run --rm entrypoint-demo bye                 # hello from ENTRYPOINT bye    (added to the end)
docker run --rm entrypoint-demo ls /                # hello from ENTRYPOINT ls /   (ls never runs)
docker run --rm --entrypoint ls entrypoint-demo /   # lists /   (replaced with --entrypoint)
```

In the first three, whatever comes after the image name gets added to the end:
![dockerENTRYPOINTDemoArgs](_posts/images/dockerENTRYPOINTDemoArgs.png)

With `CMD`, `ls /` listed the files. Here, `ls` and `/` are just two more words for `echo` to print.

`ENTRYPOINT` can still be replaced, but it has to be done explicitly with `--entrypoint`. This time, `ls` really runs and lists the files (only the first few are shown here):
![dockerENTRYPOINTDemoOverride](_posts/images/dockerENTRYPOINTDemoOverride.png)

```text
$ docker run --rm --entrypoint ls entrypoint-demo /
bin
boot
dev
etc
...
```

So `ENTRYPOINT` is a good fit when the image is a tool that should always run the same program.

The AWS CLI image is a good real-world example. [Its Dockerfile](https://github.com/aws/aws-cli/blob/v2/docker/Dockerfile) ends with `ENTRYPOINT ["/usr/local/bin/aws"]` and has no `CMD`, so everything after the image name goes to `aws`:
```bash
docker run --rm amazon/aws-cli --version   # aws --version
docker run --rm amazon/aws-cli s3 help     # aws s3 help
```

## What Happens to the Base Image's CMD Instruction?
`entrypoint-demo` is built on top of `ubuntu:24.04`, which already has `CMD ["/bin/bash"]`. So why didn't it print `hello from ENTRYPOINT /bin/bash`? Because adding `ENTRYPOINT` in the new image's Dockerfile resets the `CMD` that came from the base image ([source](https://docs.docker.com/reference/dockerfile/#understand-how-cmd-and-entrypoint-interact)). If the new image still needs a `CMD`, it has to be written again there.

However, it doesn't work the other way around. Adding `CMD` in the new image's Dockerfile doesn't reset the `ENTRYPOINT` from the base image. This is another reason why `CMD` makes more sense for base images. If `ubuntu` ended with `ENTRYPOINT ["/bin/bash"]` instead, an app built on top of it would break:
```dockerfile
FROM ubuntu:24.04
# would run /bin/bash node src/index.js
CMD ["node", "src/index.js"]
```
Bash would try to run `node` as a shell script and fail. Every image built on top of `ubuntu` would have to clear or replace that `ENTRYPOINT` first.

# Using Both
When a Dockerfile has both, `CMD` is no longer a command of its own. It becomes the default arguments for `ENTRYPOINT`.

Here is a small example with `ping`:
```dockerfile
FROM alpine:3.20
ENTRYPOINT ["ping", "-c", "3"]
CMD ["localhost"]
```
- `ENTRYPOINT` is the part that stays: `ping -c 3` sends 3 pings and then stops.
- `CMD` is the part that can change: the address to ping, which is `localhost` by default.

I ran the image twice, first with nothing after the image name, and then with `8.8.8.8` (Google's public DNS server):
```bash
docker build -t ping-demo .
docker run --rm ping-demo            # ping -c 3 localhost
docker run --rm ping-demo 8.8.8.8    # ping -c 3 8.8.8.8   (only CMD is replaced)
```

Without any arguments, it pings `localhost` from `CMD`:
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

With `8.8.8.8` after the image name, it pings `8.8.8.8` instead of the `localhost` from `CMD`. The `ping -c 3` part stays the same:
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

This seems like a useful pattern. `ENTRYPOINT` fixes the program, and `CMD` gives it a sensible default that users can change.

Interestingly, when writing a Dockerfile, it doesn't matter which one comes first. With the two lines in `ping-demo` swapped, it still runs `ping -c 3 localhost`:
```dockerfile
FROM alpine:3.20
CMD ["localhost"]
ENTRYPOINT ["ping", "-c", "3"]
```
But isn't an image built line by line, from top to bottom? It is, but not every line adds files to the image. An image has two parts:
- Layers (files): `RUN`, `COPY` and `ADD` add these, and they stack on top of each other, so the order matters.
- Config (settings): `CMD` and `ENTRYPOINT` go here. Each one has its own slot, so it doesn't matter which one gets filled first.

This shows up in `docker history`. It lists every instruction, newest first, even the `CMD` that came from the `alpine` image:
![dockerPingDemoHistory](_posts/images/dockerPingDemoHistory.png)

Here are just the two relevant columns:
```text
$ docker history ping-demo
CREATED BY                                      SIZE
ENTRYPOINT ["ping" "-c" "3"]                    0B
CMD ["localhost"]                               0B
CMD ["/bin/sh"]                                 0B
ADD alpine-minirootfs-3.20.10-x86_64.tar.gz …   8.47MB
```
The `CMD` and `ENTRYPOINT` lines are all `0B` because they only change settings and don't add any files. Only `ADD`, which adds Alpine's files, takes up space.

`CMD` and `ENTRYPOINT` don't run anything during the build either. When the container starts, Docker joins the two into one command, always with `ENTRYPOINT` first and `CMD` after it.

Unlike the `CMD` from the base image, which `ENTRYPOINT` resets, a `CMD` in the same Dockerfile stays.

# Multiple CMD and/or ENTRYPOINT in the Dockerfile
What happens if a Dockerfile has more than one of each? For example:
```dockerfile
FROM ubuntu:24.04
ENTRYPOINT ["echo", "not testing:"]
CMD ["hello world"]
CMD ["hello me"]
ENTRYPOINT ["echo", "testing:"]
```

This is a quick demo to see how it behaves:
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

Only the last `CMD` and the last `ENTRYPOINT` were used, so only `testing: hello me` got printed. Docker also warned about both of them during the build: "only the last one will be used".

This is because each of them has only one slot in the config, so a new line overwrites the old one. The final values are in the output of `docker inspect`, under `Entrypoint` and `Cmd`:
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
One slot for each is enough because a container is built around one main process. If Docker ran every `CMD`, it would have to guess whether to run them one by one or all at once, and what to do when one of them fails.

# Two Ways to Write CMD and ENTRYPOINT
The command for `CMD` and `ENTRYPOINT` can be written in either exec form or shell form:
```dockerfile
# exec form (a JSON array)
CMD ["node", "src/index.js"]

# shell form
CMD node src/index.js
```
With the exec form, Docker runs `node src/index.js` directly. With the shell form, Docker runs it through a shell, so what actually runs is `/bin/sh -c 'node src/index.js'`.

Exec form:
- Pros:
    - The app is the main process (PID 1), so it gets the stop signal from `docker stop` directly.
    - It works in images that don't have a shell.
- Cons:
    - Shell features like variables (`$HOME`), pipes and `&&` don't work. `CMD ["echo", "$HOME"]` literally prints `$HOME`.
    - It has to be valid JSON. With single quotes, or a comment on the same line, Docker treats it as the shell form.

Shell form:
- Pros:
    - Shell features work, and can be written just like how the command would be written in a terminal.
- Cons:
    - The shell usually becomes the main process, so the stop signal may not reach the app.
    - The image needs to have a shell.

The form also changes how `ENTRYPOINT` and `CMD` are combined. [Docker's documentation](https://docs.docker.com/reference/dockerfile/#understand-how-cmd-and-entrypoint-interact) has a table for this. Each cell is the command that actually runs:

|                              | No `ENTRYPOINT`              | `ENTRYPOINT exec_entry p1_entry` (shell form) | `ENTRYPOINT ["exec_entry", "p1_entry"]` (exec form) |
| ---------------------------- | ---------------------------- | --------------------------------------------- | --------------------------------------------------- |
| No `CMD`                     | error, not allowed           | `/bin/sh -c exec_entry p1_entry`              | `exec_entry p1_entry`                               |
| `CMD ["exec_cmd", "p1_cmd"]` | `exec_cmd p1_cmd`            | `/bin/sh -c exec_entry p1_entry`              | `exec_entry p1_entry exec_cmd p1_cmd`               |
| `CMD exec_cmd p1_cmd`        | `/bin/sh -c exec_cmd p1_cmd` | `/bin/sh -c exec_entry p1_entry`              | `exec_entry p1_entry /bin/sh -c exec_cmd p1_cmd`    |

- With a shell form `ENTRYPOINT`, `CMD` and the `docker run` arguments are ignored.
- With an exec form `ENTRYPOINT` and a shell form `CMD`, `/bin/sh -c ...` is passed as arguments.

# Summary
When I first read the documentation, `CMD` and `ENTRYPOINT` looked like two names for the same thing. But after some research and messing around with them myself, it was clear they were built for their own different reasons and purposes. `CMD` sets a default command that is easy to replace, and `ENTRYPOINT` sets the program that always runs, unless it's replaced with `--entrypoint`. When a Dockerfile has both, `CMD` becomes the default arguments for `ENTRYPOINT`.

This is how I think of them now:
- `CMD` is for a default command that might get replaced, like in base images.
- `ENTRYPOINT` is for a container that always runs the same program, with `CMD` as its default arguments.
- I'd stick with the exec form for both.

Another thing that I learned from this was that both are just settings saved in the image. I thought of a Dockerfile as layers stacked from top to bottom, so I expected the order of the two lines to matter. Running small demos and checking them with `docker history` and `docker inspect` cleared that up for me.

# References
- https://docs.docker.com/reference/dockerfile/#cmd
- https://docs.docker.com/reference/dockerfile/#entrypoint
- https://docs.docker.com/reference/dockerfile/#understand-how-cmd-and-entrypoint-interact
