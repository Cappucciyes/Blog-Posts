---
layout: post
date: 2026-12-21
series: Learning Docker
tags:
  - Docker
  - container
title: "Learning Docker 1: What is Docker?"
description: "Docker basics: how containers differ from VMs, how images, registries and the Docker daemon fit together, and the commands to build, share and run containers."
lang: en
---
# Preface
Docker is one of many useful tools that I reach out to when I want to start a new project. However, whenever I start a new project with Docker, I end up googling the same things: how containers work, how image tags work, some terminology etc. So I wanted to take some time and jot down some concepts and mental models to remember. 

This post breaks down the core concepts and big picture of Docker and container technologies, based on what I've understood so far.

# What is a Container?
## Shipping Containers, but for Software
![realContainers](_posts/images/realContainers.png)

The name comes from shipping containers, and the analogy works pretty well. Before standard shipping containers, goods of every shape and size had to be loaded onto ships one by one, with careful consideration of how they might affect each other. Once everything went into a box of a standard size, ships, cranes and trucks didn't need to care about what was inside anymore. They just needed to know how to handle and transport the box.

Containers in software do the same thing. The application goes in a box together with everything it needs to run (the runtime, libraries, config files), and any machine that can run containers can run that box the same way.

![dockerSameContainerEverywhere](_posts/images/dockerSameContainerEverywhere.png)

This is how containers fix the classic "but it works on my machine!" problem. Since the container carries its own environment, it doesn't matter which libraries are installed on the production server or on my laptop. The same container runs in development, testing and production.

## A Container is Just a Process
A container is not a small VM. It doesn't have its own operating system or its own kernel. In a nutshell, it's a regular process on the host, and the Linux kernel isolates it so that it looks like it's the only process on the whole system. It sees its own file system, its own network and its own process tree, but under the hood, it's sharing the host's kernel with every other process.

The kernel pulls this off with a few of its own features: namespaces, cgroup and a OverlayFS

## Containers vs. VMs
![containersVsVM](_posts/images/containersVsVM.webp)
(image source : Kubernetes in Action, 2nd Edition, Manning)

A VM is another way of isolating applications. A hypervisor splits the hardware's resources into VMs, and each VM runs its own guest OS with its own kernel. (There are two types of hypervisors. Type 1 runs directly on the hardware, like Proxmox. Type 2 runs on top of a host OS, like VirtualBox.)

Compared to VMs, containers are different in a few ways:
- Overhead: each VM runs a whole OS with its own system processes, on top of the application. A container is just one more process on the host, so there are no duplicate system processes. This means a lot more containers than VMs can fit on the same machine.
- Start-up time: starting a VM means booting an OS. Starting a container means starting a process, which is much faster.
- Isolation: VMs are more isolated. Each VM has its own kernel, and the hypervisor separates them at the hardware level. Containers all share the host's kernel, so a kernel bug or a misconfiguration can affect every container on the host.
- Memory: each VM gets its own chunk of memory, while containers share the host's memory (unless there's a limit set).

### "Runs Anywhere"... Mostly
But "it runs anywhere" isn't completely true either. Since containers share the host's kernel, there are some limits:
- Kernel: if an app needs a specific kernel version or a kernel module that the host doesn't have, it won't run.
- CPU architecture: an image built for x86 (amd64) won't run on an ARM machine (arm64) just because Docker is installed. It has to be built for that architecture. The good news is that many images on Docker Hub are multi-architecture, so Docker pulls the right one. Otherwise, it takes emulation or a VM.
- Operating system: Linux containers need a Linux kernel. Fun fact: on Windows and macOS, Docker Desktop actually runs a small Linux VM under the hood. So on Windows, the containers are running inside a VM anyway.

Note that this is an issue that depends on the runtime environment.
# What is Docker?
Docker is a platform for packaging, distributing and running applications. Basically, it's one of many implementations of containers, and it's not the one that invented them. The kernel features behind containers had been around for years, and LXC (Linux Containers) was already using them before Docker came along. What Docker did when it came out in 2013 was wrap those features into a workflow that developers actually wanted to use:
- Dockerfile: describe how to build an image as code
- Image layers: build images out of layers that can be cached and reused
- Docker Hub: share images with others, kind of like GitHub but for images
- CLI: build, share and run containers with a few simple commands

Being able to package, share and deploy an app this easily was a big deal at the time, so Docker spread really fast.

Docker isn't the only option today. There are others like Podman and CRI-O. As far as I understand, they can all work with the same images because of the OCI (Open Container Initiative), which defines standard formats for container images and runtimes. So an image I build with Docker can run on Podman or on a Kubernetes cluster.

# How It Works
## Image, Registry and Container
There are three things to know:
- Image: a packaged bundle that has the application, the entire file system it needs, and some metadata like which command to run and which ports it listens on. Basically like a zip file or a tarball. An image is read-only and never changes once it's built.
- Registry: a place to store images. An image gets pushed to a registry from one computer and pulled from another. Docker Hub is the default public registry, but there are others like GitHub Container Registry, Amazon ECR, or a self-hosted one.
- Container: a running instance of an image. Docker adds a thin writable layer on top of the image and starts the process.

The way I remember it: an image is to a container what a program is to a process (or what a class is to an object). Many containers can run from one image at the same time, and each one has its own state, like running or exited. A few more differences:
- An image is identified by its name and tag (e.g. `nginx:1.25-alpine`). A container is identified by its ID or name.
- Images are shared through registries. A container lives on one host and isn't shared.

## Docker is a Client-Server Application
![dockerClientServerArchitecture](_posts/images/dockerClientServerArchitecture.png)

One thing that's easy to miss: when I type a `docker` command, the `docker` program isn't the one doing the work. It's just a client. It sends the request to the Docker daemon (`dockerd`) through a REST API, and the daemon does the actual work. It builds images, keeps the local image store, creates and runs containers, and talks to registries. Since it's an API, the client doesn't even have to be on the same machine as the daemon.

This is also why most `docker` commands need `sudo` on Linux. The client talks to the daemon through a socket (/var/run/docker.sock). According to Docker's [post-installation guide](https://docs.docker.com/engine/install/linux-postinstall/), root owns that socket, so other users can only reach it with `sudo` unless they're in the `docker` group.

## Build, Ship and Run
![dockerBuildShipRun](_posts/images/dockerBuildShipRun.png)

### Install
Docker's docs provide [this guide](https://docs.docker.com/engine/install/ubuntu/) for installing Docker on Ubuntu. It covers a few different ways to do it. With the "Install using the apt repository" one, Docker can also be updated with `apt` later on.

In a nutshell:
1. Uninstall any conflicting packages (Ubuntu's own `docker.io` package is one of them)
2. Set up Docker's `apt` repository (the guide has the commands)
3. Install the Docker packages
4. Run the `hello-world` image to check that everything works

Once the repository is set up, steps 3 and 4 are just two commands:
```bash
sudo apt install docker-ce docker-ce-cli containerd.io docker-buildx-plugin docker-compose-plugin
sudo docker run hello-world
```

### Build
Building an image starts with a Dockerfile. Docker's docs provide [this guide](https://docs.docker.com/learn/content/write-your-first-dockerfile/) that writes one from scratch. In this section, I wrote some part of the documents that I found very useful.

The command to build an image is `docker build -t <image-name> .`:
- `-t` gives the image a name
- `-f` points to the Dockerfile. It defaults to `./Dockerfile`, so it can usually be left out
- the `.` at the end is the build context, the directory whose files the build can use

Dockerfile instructions that come up the most (the [Dockerfile reference](https://docs.docker.com/reference/dockerfile/) has the full list):
- `FROM`: sets the base image, where every build starts
- `WORKDIR`: sets the working directory for the instructions after it (kind of like `cd`)
- `COPY` / `ADD`: adds files to the image
- `RUN`: runs a command while building (e.g. `apt-get update -y`)
- `ENV`: sets an environment variable, which stays at build time and at runtime
- `USER`: sets which user runs the instructions after it and the container itself (root by default)
- `EXPOSE`: documents which port the app uses. It doesn't actually publish the port.
- `CMD`: the default command when the container starts, can be overridden
- `ENTRYPOINT`: the executable that always runs, with `CMD` as its arguments

#### The build context and .dockerignore
The `.` at the end of the build command decides which files the build can use. Quick summary of [this part of the guide](https://docs.docker.com/learn/content/write-your-first-dockerfile/#the-build-context-and-dockerignore):
- `COPY` can only reach files inside the build context, so something like `COPY ../secret ./` doesn't work.
- Unneeded files (logs, build output, a local `node_modules`) can slow down the build, and a secret file like `.env` can end up in the image by accident.
- A `.dockerignore` file at the root of the build context keeps those files out.
- It looks like a `.gitignore`, but a plain name only matches at the root. `node_modules` ignores `./node_modules` but not `./backend/node_modules`. `**/node_modules` ignores it everywhere.

### Ship
```bash
sudo docker search ubuntu   # search Docker Hub
sudo docker pull ubuntu     # download the image to the local image store
sudo docker login
sudo docker push <dockerhub-username>/<image-name>:<tag>
```
Pushing only works if the image is named the right way (see [naming convention](#container-naming-convention)). Docker's docs have [a guide](https://docs.docker.com/learn/content/share-your-image-on-docker-hub/) for the whole process, from logging in to pushing an image.

### Run
A container goes through a few states, and there's a command for each step:
```bash
sudo docker create --name web -p 8080:80 nginx:1.25   # create only, status: Created
sudo docker ps -a                                     # docker ps alone only shows running containers
sudo docker start web                                 # Created/Exited -> Running
sudo docker stop web                                  # SIGTERM, then SIGKILL if it doesn't stop in time
sudo docker rm web                                    # delete the container (the image stays)
```
`docker create` first looks for the image in the local image store. If it isn't there, it pulls it from Docker Hub and then creates the container. At this point, nothing is running yet.

Most of the time, `docker run` is enough, since it does all of that in one line: pull (if needed), create and start.
```bash
# nginx in the background, reachable at http://localhost:8080
sudo docker run -d --name web -p 8080:80 nginx:1.25

# a throwaway Ubuntu shell, the container gets deleted on exit
sudo docker run -it --rm ubuntu:22.04 bash
```
Common `docker run` options:
- `-d`: detached, runs in the background
- `-p HOST:CONTAINER`: publishes a container's port on the host
- `--name`: gives the container a name
- `-e KEY=VAL`: sets an environment variable
- `--rm`: deletes the container when it exits (really handy for quick tests)
- `-it`: interactive + TTY, needed for a shell
- `--restart`: restart policy (e.g. `always`)

### Getting Inside a Running Container
```bash
sudo docker exec -it web bash                  # open a shell inside the container
sudo docker exec web ls /etc/nginx             # run a single command
sudo docker logs -f --tail 100 web             # just watch the output
sudo docker cp web:/etc/nginx/nginx.conf ./    # copy files (works on stopped containers too)
```
`exec` and `attach` are easy to mix up:
- `docker exec` starts a new process inside the container. On `exit`, only that process ends, and the container keeps running. This is the usual way to get a shell inside a container.
- `docker attach` connects the terminal to the container's main process (PID 1). Ctrl+C here might stop the main process, and the whole container with it. Ctrl+P and then Ctrl+Q gets out safely (this only works if the container was started with `-it`).

Also, not every image has `bash`. Alpine-based images only have `sh`.

# Container Naming Convention
An image name has up to four parts:
```text
registry/namespace/repository:tag
docker.io/library/ubuntu:latest
```
- registry: where the image is stored. If it's left out, Docker uses Docker Hub (`docker.io`). It can have a port too, like `localhost:5000/my-app`.
- namespace: the user or organization that owns the image. On Docker Hub, if it's left out, Docker uses `library`, which is where the official images live.
- repository: the image's name
- tag: the version. If it's left out, Docker uses `latest`.

So with `docker pull ubuntu`, Docker fills in the blanks step by step:
1. `ubuntu` becomes `ubuntu:latest`
2. `ubuntu:latest` becomes `library/ubuntu:latest`
3. `library/ubuntu:latest` gets pulled from Docker Hub, as `docker.io/library/ubuntu:latest`

This also shows up in the output of `docker pull`:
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

Two things to remember:
- `latest` sounds like it means the newest version, but it doesn't. It's just the default tag name. It points to whatever was last pushed with the `latest` tag, which might not be the newest version at all. For reproducible builds, a specific tag like `nginx:1.25-alpine` is better.
- Pushing to `library` doesn't work. If the image name has no namespace, Docker fills in `library` just like it did with `ubuntu`, and tries to push it to the official images. Only Docker can do that, so the push gets denied. To push to my own account, my Docker Hub username has to be in the name, like `<dockerhub-username>/<image-name>:<tag>`. `docker tag` gives an existing image a new name.

# Wrapping Up
A container is an isolated process that carries its own environment, an image is the read-only package it runs from, and Docker is one of the tools that builds, shares and runs them. Even the image name is just `registry/namespace/repository:tag`, with some blanks filled in by Docker.

Writing all of this down here gave me a chance to go over and review the basics. It is quite surprising to see what is happening underneath the tools that you use often. And it is an added bonus that once you know the general picture of what is happening, it is more easier to remember some basic syntax and usages.

# References
- https://docs.docker.com/engine/
- https://docs.docker.com/engine/install/ubuntu/
- https://docs.docker.com/learn/content/write-your-first-dockerfile/
- https://docs.docker.com/learn/content/share-your-image-on-docker-hub/
- https://docs.docker.com/reference/cli/docker/
- https://docs.docker.com/reference/dockerfile/
- https://opencontainers.org/
