---
layout: post
date: 2026-12-05
series: Setting up My Homelab
tags:
  - homelab
  - proxmox
  - tailscale
  - https
title: "Setting up My Homelab Part 1: Basic Setup"
description: "Setting up Proxmox on a NUC 15 Pro mini PC, with Tailscale for remote access instead of port forwarding and an auto-renewed HTTPS certificate for the web GUI."
lang: en
aliases:
  - Homelab-Setup-Series-1
---
# Preface
I wanted a workstation to set up a homelab where I can test a bunch of new things like Kubernetes and Kafka. I was able to get myself a [NUC 15 Pro](https://www.asus.com/displays-desktops/nucs/nuc-mini-pcs/asus-nuc-15-pro/) (Intel Core Ultra 7 255H, 64GB of RAM). I wanted my mini PC to have at least 128GB of RAM, but such mini PCs cost about the same as a used car nowadays. It is now the end of the year 2026, and I thought there would be no better time to set this up. This is just an initial setup where the goal is to get it up and running. I hope to keep upgrading my homelab as I go on.
# Requirements
The purpose of my homelab was something like a sandbox environment that I could access anywhere and any time. If I were to break the requirements down it would look something like this:
1. Should be able to set up a bunch of test environments that I can download, install and/or test things
    1. Should be able to create a new test environment with minimal settings whenever I need to and should not affect other VMs or test environments that are running on the server
    2. Should be able to easily take down the test environment without affecting others.
    3. basically follow ETC principle - EASIER TO CHANGE
2. Should be able to access this homelab anywhere with my laptop
    1. should be secure. 

## Tackling Requirement 1: A Bunch of VMs Should Do
The first thing that came to mind when I wrote down the first requirement was that being able to spin up and take down some VMs would solve this problem. I can use a single instance of VM or cluster of VMs to try out different things without interfering with others, unless I actively try to make one depend on the other. Since this is my first time setting up things like this, I decided to take a look at one of the most popular hypervisor solutions, Proxmox.

Long story short, I decided to stick with Proxmox for these following reasons. So far, I haven't found any dealbreakers or inconveniences while working with Proxmox. Maybe after some time working with it I will update this post and add some noticeable cons.
### The Web GUI 
![proxmoxGUI](https://pve.proxmox.com/mediawiki/images/a/a3/Proxmox-VE-Cluster-Summary.png)
(source : https://pve.proxmox.com/wiki/Main_Page)

Proxmox comes with a web GUI you can access via the IP address you set during the installation process. It works as Proxmox's management console, so you can manage pretty much everything from there. Easy access and relatively clean GUI seemed easy to get used to. Not only that, but there are tons of resources that explain what each part of the web GUI does, like this video: https://www.youtube.com/watch?v=1PGRpx7xgmo
### Simple Setup and A Familiar Environment
Proxmox, in a nutshell, is a virtualization layer on top of Debian-based Linux. You have access to shell, apt, git and other things that you'll be familiar with if you ever used Ubuntu or Linux Mint.

Not only that, unlike some other hypervisor solutions, you just need to install this one piece of software on your machine to get it up and running. Some hypervisors as far as I know require you to install multiple programs to manage the system, there can be a separate software to provision VMs and one that manages VMs for example.
### Good Documentation and Active Community
Proxmox is well documented and you can find lots of explanations, often with examples and sometimes with pictures to help you. Not only that, it gives you lots of options to access the documentation:
- you can access offline documentation via `https://your.proxmox.server:port/pve-docs/index.html`
- you can check it online https://pve.proxmox.com/wiki/Main_Page
- Or you can download it [here](https://www.proxmox.com/en/downloads/proxmox-virtual-environment/documentation) if you prefer to have a copy of it.

And most importantly, Proxmox having a big and active community really helps from a user's perspective. If you want to do something, just type it out and add "Proxmox" at the end of the sentence and google it. There will be at least one person who had the same question as you. Some nice guy on the internet has probably written a short solution or hints that can help you out as well. Even better, you might stumble across actively managed scripts or mods that can solve your problem.
## Tackling Requirement 2: Port Forwarding is Scary
Sometimes I have to work outside of my house due to lectures and some other activities. But I didn't want that to stop me from accessing my homelab. So I needed a way to be able to access it anywhere.

Port forwarding was the first thing that came into my mind. If you've used Windows' remote access feature, you'd know that port forwarding is one of the easiest ways to get it up and running. But as I was doing research on port forwarding, there were more posts and resources emphasizing the dangers of port forwarding rather than how to set it up safely. Not only that, to properly and safely do port forwarding setup takes a lot of work (authentication, isolating the homelab from the rest of the LAN, etc.).

The other option was using Tailscale. Tailscale, as far as I understand, is built on top of the WireGuard protocol. It establishes end-to-end encrypted connections between the machines you want to connect. But only the devices connected to my Tailscale network (a "tailnet") can connect to my homelab. This means either I have to carry around one of the machines that is already in the tailnet or have to add whatever device I am using to my tailnet when I don't have it on me. However, I figured that wouldn't be much of a problem since I would almost always have my laptop on me. So I decided to go with Tailscale.
# Setting up and Installing Proxmox
<iframe width="560" height="315" src="https://www.youtube-nocookie.com/embed/lFzWDJcRsqo" title="YouTube video player" frameborder="0" allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share" referrerpolicy="strict-origin-when-cross-origin" allowfullscreen></iframe>
For setting up Proxmox, I followed the YouTube video shown above. This video is great because it will teach you how to create VMs and LXC containers as well. 

Just be aware, as of November 2026, the community script `Proxmox VE Post Install` introduced in it now goes by `PVE Post Install` and you can find it [here](https://community-scripts.org/scripts/post-pve-install).
# Setting up Tailscale
Setting up Tailscale is a lot simpler than it sounds and not only is there descriptive official documentation (e.g. https://tailscale.com/docs/how-to/quickstart) but also tons of tutorials and resources out there explaining how to set up Tailscale for each machine. Since Tailscale allows us to form a tailnet with unlimited machines and up to 6 members in that tailnet (as of November 2026), I formed a tailnet that includes my phone, my laptop and my mini PC.

In a nutshell, all I had to do was:
1. Install Tailscale on a machine I wanted to be in my tailnet
2. Start up Tailscale
3. Log in (with the same Tailscale account I've been using with other machines in my tailnet)
4. Repeat for all of the machines I want to add to my tailnet

## Getting Rid of "Potential Security Risk Ahead"  Warning
One extra setup I decided to do was making a "safe" HTTPS connection to the web GUI from my laptop. This is an optional step I could've skipped, but getting blocked by my own browser whenever I tried to open the web GUI on my laptop was annoying.
![proxmoxWebGUIAcceptRiskContinue](_posts/images/proxmoxWebGUIAcceptRiskContinue.webp)
(image source : https://www.linuxtechi.com/install-proxmox-ve-on-bare-metal/)

Browsers stop you from accessing the web GUI because by default, it uses a self-signed certificate. Normally, blocking me from connecting to such webpages is the right thing to do. However, it annoys me because it seems like the browser is blocking me from doing what I know I want to do. 

The good news is, Tailscale's docs provide [this guide](https://tailscale.com/docs/integrations/proxmox#enable-https-access-to-the-proxmox-web-ui) that explains in detail what you need to do. You can follow this step and easily set up a properly signed certificate on your machine. Following are my experience going through those steps.

### Writing the script
The script comes straight from [this guide](https://tailscale.com/docs/integrations/proxmox#enable-https-access-to-the-proxmox-web-ui). It asks Tailscale for a certificate for my mini PC's tailnet name, then tells Proxmox to use that certificate for the web GUI. It needs `jq` to read Tailscale's JSON output, so I installed that first.

```bash
apt -y install jq
```

Then I saved the script as `update_cert.sh` (full path: `/path/to/scripts/update_cert.sh`).

```bash
#!/bin/bash
NAME="$(tailscale status --json | jq '.Self.DNSName | .[:-1]' -r)"
tailscale cert "${NAME}"
pvenode cert set "${NAME}.crt" "${NAME}.key" --force --restart
```

However, my first attempt to run this script gave me the following error:
![tailscale_getting_tls_cert_failed](_posts/images/tailscale_getting_tls_cert_failed.png)
As the error says, my Tailscale account wasn't allowed to get TLS certificates yet. HTTPS certificates have to be turned on for the tailnet first:
1. open https://console.tailscale.com/admin/dns (or admin console -> Network -> DNS)
2. under "HTTPS Certificates", hit the `Enable HTTPS...` button

![tailscale_enable_https](_posts/images/tailscale_enable_https.png)

After a quick configuration fix, everything worked the way I wanted it to work.
![tailscale_getting_tls_cert_worked](_posts/images/tailscale_getting_tls_cert_worked.png)

This time the script wrote the certificate and the key, set them as Proxmox's certificate, and restarted `pveproxy`. The certificate is for the tailnet name, so the warning only goes away when I open the web GUI with that name (`https://<name>.<your-tailnet>.ts.net:8006`), not with the IP address.

The certificate expires after a while (Tailscale's certificates come from Let's Encrypt, which last 90 days as of November 2026), so I wanted the script to run on its own. The guide suggests a cron job. First, make the script executable, then open the crontab:
```bash
chmod +x /path/to/scripts/update_cert.sh
crontab -e
```
If this is your first time using `crontab -e`, it asks you to choose an editor. I recommend Vim.

Then add this line, which runs the script every 12 hours (at 00:00 and 12:00):
```text
0 */12 * * * /path/to/scripts/update_cert.sh
```
- `--restart` restarts `pveproxy` every run, so the web GUI may disconnect for a moment twice a day.
- Note that cron runs the script from root's home folder, so the certificate files end up in `/root` instead of `/path/to/scripts/`.

# Up Next... in Part 2
My current setup fulfils the requirements and I am quite happy about it. I had to look through a lot of options and do a lot of googling to figure out exactly how I wanted to set this up. This allowed me to look into a variety of different technologies and also gave me a chance to do a quick, light review of networking and virtualization basics. Though the research was hard, the execution up to this point was much easier than I expected. I hope my experience has helped you in one way or another. 

There was one more thing I wanted to add before I called it a day. I wanted to be able to check the CPU temperature. However, I thought it would be a good idea to give that journey its own post.
# References
- https://tailscale.com/docs/how-to/quickstart
- https://tailscale.com/docs/install/linux
- https://tailscale.com/docs/integrations/proxmox#enable-https-access-to-the-proxmox-web-ui
- https://www.youtube.com/watch?v=lFzWDJcRsqo
- https://www.youtube.com/watch?v=1PGRpx7xgmo