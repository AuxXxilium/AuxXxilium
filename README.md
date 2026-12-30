<div align="center">

<img src="screenshots/logo-banner-rounded.png" width="845" alt="AuxXxilium">

<br>

# 🚀 Projects for NAS, virtualization, the web and more

Boot loaders and apps for DSM, a full hypervisor, a desktop system in the making, two browser strategy games, a time tracking app and a shared UI kit.

[![nDesk](https://img.shields.io/badge/help_%26_community-nDesk-0D9488?style=for-the-badge)](https://ndesk.xpenology.tech)
[![Wiki](https://img.shields.io/badge/read_first-blue?style=for-the-badge&label=wiki&color=%230066CC)](https://xpenology.tech/documentation)

</div>

<h2 align="center">📦 Arc Ecosystem - loaders and services for DSM 7.x</h2>

<a href="#arc"><img align="left" src="screenshots/badges/arc.svg" alt="Arc"></a> [**Arc**](#arc) · [Repo](https://github.com/AuxXxilium/arc) · [Download](https://github.com/AuxXxilium/arc/releases/latest)<br>Redpill loader, that turns almost any x64 PC, mini-PC or VM into a DSM box from your browser<br clear="left">

<a href="#arx"><img align="left" src="screenshots/badges/arx.svg" alt="Arx"></a> [**Arx**](#arx) · [Repo](https://github.com/AuxXxilium/arx) · [Download](https://github.com/AuxXxilium/arx/releases/latest)<br>The evolution of Arc, set up entirely from your browser<br clear="left">

<a href="#flash"><img align="left" src="screenshots/badges/flash.svg" alt="Flash"></a> [**Arc/Arx Flash**](#flash) · [Repo](https://github.com/AuxXxilium/arc-flash) · [Download](https://github.com/AuxXxilium/arc-flash/releases/latest)<br>USB writer that flashes and updates loader sticks without losing settings<br clear="left">

<a href="#kernel"><img align="left" src="screenshots/badges/kernel.svg" alt="Kernel"></a> [**Arc Custom Kernel**](#kernel) · [Repo](https://github.com/AuxXxilium/arc-custom)<br>DSM kernels with modern GPU, network and storage drivers<br clear="left">

<a href="#connect"><img align="left" src="screenshots/badges/connect.svg" alt="Connect"></a> [**Arc Connect**](#connect) *(beta)*<br>Reach your NAS from anywhere without port forwarding<br clear="left">

<a href="#web"><img align="left" src="screenshots/badges/web.svg" alt="Web"></a> [**Arc Web Management**](#web) · [Portal](https://arc.auxxxilium.tech)<br>Config backup, free DDNS, live monitoring and benchmarks<br clear="left">

<a href="#ndesk"><img align="left" src="screenshots/badges/ndesk.svg" alt="nDesk"></a> [**nDesk**](#ndesk) · [Open](https://ndesk.xpenology.tech)<br>The community and support platform: release news, forum, helpdesk and voice<br clear="left">

<h2 align="center">🖥️ DSM Apps - install from Package Center → Community</h2>

<a href="#control"><img align="left" src="screenshots/badges/control.svg" alt="Control"></a> [**Arc Control**](#control)<br>Loader config, monitoring, fan and CPU tuning right on the DSM desktop<br clear="left">

<a href="#vmm"><img align="left" src="screenshots/badges/vmm.svg" alt="VMM"></a> [**Arc VMM**](#vmm) *(beta)*<br>QEMU/KVM hypervisor for DSM with real PCI and GPU passthrough<br clear="left">

<a href="#container"><img align="left" src="screenshots/badges/container.svg" alt="Container"></a> [**Arc Container**](#container) *(beta)*<br>Container manager with its own, current Docker engine<br clear="left">

<a href="#proxy"><img align="left" src="screenshots/badges/proxy.svg" alt="Proxy"></a> [**Arc Proxy**](#proxy) *(beta)*<br>Your services and containers under your own hostnames, with certificates and access rules<br clear="left">

<a href="#ai"><img align="left" src="screenshots/badges/ai.svg" alt="AI"></a> [**Arc AI**](#ai) *(beta)*<br>Local LLMs on your NAS GPU plus the big online AI providers in one chat<br clear="left">

<a href="#nvidia"><img align="left" src="screenshots/badges/nvidia.svg" alt="NVIDIA"></a> [**Syno NVIDIA Driver**](#nvidia)<br>NVIDIA GPU driver for DSM, with CUDA, NVENC and Docker support<br clear="left">

<a href="#vcrt"><img align="left" src="screenshots/badges/vcrt.svg" alt="VCRT"></a> [**Video Compute Runtime**](#vcrt)<br>Hardware-accelerated FFmpeg for Intel, AMD and NVIDIA<br clear="left">

<h2 align="center">🧩 Other Projects - standalone, not tied to DSM</h2>

<a href="#ignis"><img align="left" src="screenshots/badges/ignis.svg" alt="Ignis HV"></a> [**Ignis HV**](#ignis) · [Repo](https://github.com/AuxXxilium/ignis-hv) · [Download](https://github.com/AuxXxilium/ignis-hv/releases/latest)<br>All-in-one hypervisor for VMs, containers and apps, managed from the browser<br clear="left">

<a href="#ignis-dx"><img align="left" src="screenshots/badges/ignis-dx.svg" alt="Ignis DX"></a> [**Ignis DX**](#ignis-dx) · Preview<br>A desktop system for your PC with the core of Ignis, for work and games<br clear="left">

<a href="#nova"><img align="left" src="screenshots/badges/nova.svg" alt="Nova"></a> [**Space Nova**](#nova) · [Repo](https://github.com/AuxXxilium/nova)<br>Browser space strategy game in an uncharted 3D galaxy<br clear="left">

<a href="#empire"><img align="left" src="screenshots/badges/empire.svg" alt="Empire"></a> [**Empire Nova**](#empire) · Preview<br>Medieval real-time strategy in the browser, with friends or against AI rulers<br clear="left">

<a href="#zeiterfassung"><img align="left" src="screenshots/badges/zeiterfassung.svg" alt="Zeiterfassung"></a> [**Zeiterfassung**](#zeiterfassung) · [Repo](https://github.com/AuxXxilium/zeiterfassung) · [Download](https://github.com/AuxXxilium/zeiterfassung/releases/latest)<br>Time tracking, jobs and work reports for trade businesses<br clear="left">

<a href="#one-ui"><img align="left" src="screenshots/badges/one-ui.svg" alt="One UI"></a> [**One UI**](#one-ui) · [Repo](https://github.com/AuxXxilium/one-ui) · [Demo](https://auxxxilium.github.io/one-ui/demo/)<br>The shared design system behind every Arc app<br clear="left">

<br>

<h2 align="center">📦 Arc Ecosystem</h2>

<p align="center"><b>Customized Redpill loaders for DSM 7.x and the services around them. Each project stands on its own, but they are built to work together.</b></p>

> [!IMPORTANT]
> * Arc, Arx and DSM are **independent** from each other - Arc and Arx are boot helpers for DSM.
> * **Commercial use is not permitted and strictly forbidden.**
> * DSM and all parts of it are under copyright / ownership by Synology Inc.
> * The loaders are free and will stay free forever. If you paid a suspicious person for it, I can't help you - I'm not connected to them.

<br>

<a id="arc"></a>

### <img src="https://img.shields.io/badge/-Arc-FF0000?style=flat-square" height="20"> Arc

The loader itself, set up entirely in its web interface. It turns almost any x64 PC, mini-PC or VM into a DSM 7.x box.

<p align="center"><img src="screenshots/arc.png" width="600" alt="Arc web UI, Model step of the setup wizard"></p>

* **Setup in the browser** - a wizard with Back and Next at `http://<loader-ip>:7080`: Model, Extras, Network, Build, then Start DSM; the machine's screen shows that address and can retry the network, set a fixed address or show the start log
* **Hardware-aware model picker** - recommends the models that fit your machine best, says why others do not, and lists what each platform and kernel supports, graphics included
* **Broad platform support** - apollolake, broadwell(nk/nkv2/ntbap), denverton, geminilake(nk), purley, r1000(nk), v1000(nk), epyc7002, epyc7003(ntb) and icelaked, DSM 7.2 to 7.4
* **Selectable custom kernel** - on the Linux 5.x platforms, choose the [Arc Custom Kernel](#kernel) (recommended) or Synology's official kernel on the Model step; the newest GPUs need the custom one
* **Smart add-ons** - grouped by category, picked for your hardware and changeable before the build; every driver module goes in, with one switch to leave the GPU drivers out
* **Hardware fixes** - optional switches such as graphics card power saving (ASPM) or CPU protection (IBRS) for DSM
* **Web tools & remote help** - a terminal and a file manager in the browser, plus one-click remote assistance for support
* **Updates itself** - from the GitHub release or from an update file, and goes back to the previous version in one step
* **Rescue toolbox** - edit cmdline and synoinfo, add a user or change a password, force-enable SSH, clear blocked addresses, restore settings, clone the loader to another disk, Format Disks and more

> [!IMPORTANT]
> Coming from Arc 4.x? Please **write the new boot image** instead of updating: replace the boot image (VM) or flash your USB stick again with the latest `arc-<version>.img.zip`, then set up the loader once more. Save your configuration first (a backup in Arc Control, or `user-config.yml` from the first partition of the old stick). Your DSM, its settings and your data stay as they are.

<sub><a href="https://github.com/AuxXxilium/arc">Repository</a> ·
<a href="https://github.com/AuxXxilium/arc/releases/latest">Releases</a></sub>

<br>

<a id="arx"></a>

### <img src="https://img.shields.io/badge/-Arx-B91C1C?style=flat-square" height="20"> Arx

The evolution of Arc - the Arc Loader, set up entirely from your browser.

<p align="center"><img src="screenshots/arx.png" width="600" alt="Arx web UI, Model step of the setup wizard"></p>

* **Setup in the browser** - a wizard with Back and Next, in plain words; the screen on the machine tells you which address to open
* **Arc at its core** - the same proven setup and build logic as the Arc Loader
* **Picks the right add-ons for you** - recognises whether it runs in a virtual machine or on real hardware, and what disks it has, and chooses to match
* **Model picker that knows your hardware** - recommends the models that fit your computer best and says why
* **Always the custom kernel** - the newest graphics out of the box: Intel up to Core Ultra 300 and the Arc A and B series, AMD up to RX 9000 and Ryzen AI 300
* **Hardware fixes** - optional fixes for CPU, memory, power saving, network and graphics, each a simple on/off switch
* **Starts DSM by itself** - once set up, switching the computer on goes straight into DSM
* **Follows DSM updates** - if DSM updates itself, Arx patches the update's own boot files on the next start and starts DSM, with no rebuild and no network needed
* **Updates itself** - with one click, or from a downloaded file when there is no internet, and goes back to the previous version in one step
* **Format Disks** - wipe disks that held another system before installing DSM
* **Works offline** - everything it needs is on the loader disk

> [!IMPORTANT]
> Coming from Arx 1.x? Arx 2.x is a major release: please **write the new boot image** (the latest `arx-<version>.img.zip`) instead of updating, then set up the loader once more. Save `loader.json` from the first partition of the old stick or a backup in Arc Control first; DSM and your data stay as they are.

<sub><a href="https://github.com/AuxXxilium/arx">Repository</a> ·
<a href="https://github.com/AuxXxilium/arx/releases/latest">Releases</a></sub>

<br>

<a id="flash"></a>

### <img src="https://img.shields.io/badge/-Flash-F97316?style=flat-square" height="20"> Arc/Arx Flash

The USB writer for Arc and Arx - put a loader on a stick, and update it later without losing its settings.

<p align="center"><img src="screenshots/arc-flash.png" width="300" alt="Arc/Arx Flash"></p>

* **Flash** - writes an Arc or Arx release to a USB stick, downloaded from GitHub or from a local `.img` / `.img.zip`
* **Update** - puts a newer release on a loader stick and keeps its settings, the DSM partition, the password and the downloaded DSM files
* **Knows your sticks** - shows which loader and version each stick holds, and only offers removable disks, never the system disk
* **Checked downloads** - images are verified against GitHub's sha256 digest, with an optional read-back check after writing
* **Backups** - the files Update saves stay on your computer, the last 3 per loader
* **One file, nothing to install** - a native app for Windows, Linux and macOS, styled like Arc Control, with a command line as well

<sub><a href="https://github.com/AuxXxilium/arc-flash">Repository</a> ·
<a href="https://github.com/AuxXxilium/arc-flash/releases/latest">Releases</a></sub>

<br>

<a id="kernel"></a>

### <img src="https://img.shields.io/badge/-Kernel-5B21B6?style=flat-square" height="20"> Arc Custom Kernel

Custom DSM kernels that add back the hardware Synology's own kernel never knew about.

* **DSM's own kernel ABI** - based on Synology's Linux 5.x kernel and compatible with DSM's prebuilt modules, with parts backported from a current Linux kernel
* **Targets** - epyc7002 for DSM 7.2, 7.3 and 7.4; geminilakenk, r1000nk and v1000nk for DSM 7.3 and 7.4; epyc7003, epyc7003ntb (PAS7700, beta) and icelaked for DSM 7.4
* **Newest GPU support** - i915, xe and amdgpu of a current Linux kernel on one graphics core for hardware transcoding: Intel from 6th gen up to Core Ultra 300 (Lunar, Panther and Wildcat Lake) and the Arc A and B series, AMD up to RX 9000 and Ryzen AI 300 *(headless - video and compute, no display output)*
* **Official or custom** - in Arc you pick the kernel under Kernel on the Model step; Synology's official kernel keeps an older graphics backport (Intel up to Arrow Lake and Arc A-series, AMD up to RX 7000). Meteor Lake and Arrow Lake (Core Ultra 100/200) run on xe with the custom kernel and on i915 with the official one. Arx always uses the custom kernel
* **NVIDIA through the driver package** - the [Syno NVIDIA Driver](#nvidia) builds its driver against each custom kernel, so a new kernel needs matching driver payloads: keep the loader and the package up to date together
* **Huge network driver set** - Realtek 2.5G/5G, Intel, Aquantia, Mellanox, Broadcom, Solarflare, QLogic, Marvell and many USB adapters, plus WireGuard and modern TCP congestion algorithms
* **Storage & sensors** - MegaRAID, mpt3sas, smartpqi, hpsa, aacraid and more, with a broad hwmon set for temperatures and fan control
* **Virtualization & extras** - VFIO/GPU passthrough, virtio-fs, Hyper-V and VMware support, exFAT/NTFS/FUSE, USB4/Thunderbolt and Coral Edge TPU drivers

<sub>Built kernels are published as <a href="https://github.com/AuxXxilium/arc-custom">Arc Custom</a>.</sub>

<br>

<a id="connect"></a>

### <img src="https://img.shields.io/badge/-Connect-10B981?style=flat-square" height="20"> Arc Connect &nbsp;<img src="https://img.shields.io/badge/beta-10B981?style=flat-square" height="18">

Reach your NAS from anywhere without port forwarding - a self-hosted alternative to QuickConnect.

* **Public HTTPS address for a NAS behind NAT** - your system becomes reachable at its own `connect` subdomain, with no router changes, no open ports and no dynamic DNS required
* **Reverse tunnel** - the NAS dials out and keeps one multiplexed connection open, so nothing has to be exposed to the internet
* **Works with DSM as-is** - the tunnel passes bytes through untouched, so DSM Web UI, File Station, Drive, Photos, Surveillance Station and the Synology mobile apps behave normally
* **Token-based access** - enter your Access Token to connect; the same token identifies your system in Arc Web Management
* **Sensors-only mode** - publish live hardware telemetry without exposing DSM at all
* **Live status** - reports whether the tunnel is up and whether DSM is actually being served, so a dashboard can tell the difference
* **Runs as a service** - installs with systemd units and reconnects automatically with backoff; on Arc installs the token is detected for you
* **Set up from Arc Control** - the Arc Connect card under Services & Patches configures and starts the client for you

> [!NOTE]
> Arc Connect is in beta. The token is the only credential in front of DSM's own login, so treat it like a password. Traffic is TLS-encrypted.

<br>

<a id="web"></a>

### <img src="https://img.shields.io/badge/-Web-2563EB?style=flat-square" height="20"> Arc Web Management

A hosted portal for your Arc systems - config backup, free DDNS, live monitoring and the community benchmark board.

* **Sign in with nDesk** - your community account, no separate password to manage
* **Register your systems** - add each loader's Access Token with a friendly name and see all of them in one place
* **Config backup & restore** - with Online backup switched on, your loader uploads its configuration and system info, so you can pull it back after a rebuild or a new disk
* **Free ArcDNS hostname** - claim a `*.arcdns.tech` name for your NAS, with optional wildcard and a built-in connection check
* **Live monitoring through Arc Connect** - diagnostics, resource and network views for a connected system, plus a direct link into DSM
* **Benchmark scoreboard** - compare CPU and GPU results with the rest of the community, best result per chip
* **Shared dark mode** - matches the look of Arc Control and the loader web config

<sub>🌐 <a href="https://arc.xpenology.tech">arc.xpenology.tech</a></sub>

<br>

<a id="ndesk"></a>

### <img src="https://img.shields.io/badge/-nDesk-0D9488?style=flat-square" height="20"> nDesk

The home of the Arc community and the place to get help - channels, a forum, a helpdesk and voice in one site.

<p align="center"><img src="screenshots/ndesk.png" width="600" alt="nDesk with a conversation in a text channel (demo data)"></p>

* **Release news** - announcement channels for Arc, Arx and Ignis HV, plus results from Arc Benchmark in #benchmark
* **Topic channels in English and German** - Arc & Arx, Apps & More, Ignis HV and Offtopic, with replies, mentions, reactions and Markdown
* **Forum** - questions and guides, one post per topic; the author or the team marks the answer, and similar posts show up while you write
* **Helpdesk** - private tickets only you and the team see, with a status that moves along as you reply
* **Voice and video** - voice channels with camera and screen sharing, encrypted end to end in the browser
* **Stays with you** - a bell for mentions, replies, direct messages and ticket updates; installs as an app with push notifications
* **Five languages** - English, German, French, Spanish and Russian

<sub>🌐 <a href="https://ndesk.xpenology.tech">ndesk.xpenology.tech</a></sub>

<br>

<h2 align="center">🖥️ DSM Apps</h2>

<p align="center"><b>The following install directly in DSM. Add the package source once, then find them in Package Center → Community.<br>Updates then arrive through Package Center like any other app - no manual <code>.spk</code> download needed.</b></p>

<br>

<a id="control"></a>

### <img src="https://img.shields.io/badge/-Control-0EA5E9?style=flat-square" height="20"> Arc Control

A DSM app that brings loader configuration, monitoring and hardware tuning to your Synology desktop - no reboot into config mode needed.

<p align="center"><img src="screenshots/arc-control.png" width="600" alt="Arc Control overview"></p>

* **Edit the loader config from DSM** - model, DSM version, serial, MACs, USB VID/PID, SataDOM, cmdline and more, with config backup
* **Add-on management** - browse, search and toggle add-ons; get notified when a loader update is available
* **Loader updates from DSM** - update and rebuild without rebooting into the loader, and go back to the previous version
* **Fleet** - your other DSM systems with Arc Control and your Ignis HV hosts at a glance, with their status and waiting updates
* **One-click reboot into any mode** - rebuild, update, config, recovery, automated, junior or UEFI
* **Live monitoring and history** - CPU, RAM, clocks, power, temperatures, disk I/O, full SMART per drive, NVMe, network throughput and GPU, plus storage health, history and a weekly report
* **CPU & power tuning that survives reboot** - thread count, governor, turbo, energy preference, P-core/E-core pinning and dynamic power saving
* **Fan control** - three-point temperature curves for Full/Cool/Quiet modes with a live graph *(needs supported hardware)*
* **Services & patches** - Arc Connect remote access, storage panel matching, HDD/SSD database, Synology Photos and Surveillance Station patches, UGREEN LED control
* **Diagnostics** - storage/CPU/encode benchmarks, speedtest, kernel log, module list, browser terminal and a one-click report for support
* **DSM integration** - desktop app tile plus a widget showing version, temperature, CPU clock, load and disk I/O

<sub>📦 Package Center → Community → **Arc Control**</sub>

<br>

<a id="vmm"></a>

### <img src="https://img.shields.io/badge/-VMM-F59E0B?style=flat-square" height="20"> Arc VMM &nbsp;<img src="https://img.shields.io/badge/beta-F59E0B?style=flat-square" height="18">

A standalone QEMU/KVM hypervisor packaged for DSM - virtual machines with real PCI passthrough, without Synology's Virtual Machine Manager.

<p align="center"><img src="screenshots/arc-vmm.png" width="600" alt="Arc VMM with its virtual machines"></p>

* **Full VM lifecycle** - create, edit, delete, start, shut down and force off; BIOS or UEFI, NUMA split, autostart
* **Flexible disks** - create qcow2/raw images, reuse existing ones, or hand a whole physical disk to a guest
* **Virtual networks** - isolated or bridged onto a NIC, with multiple adapters per machine
* **PCI & GPU passthrough** - binds the full IOMMU group to `vfio-pci`, lists devices and warns about group mates *(the thing Synology VMM cannot do)*
* **Browser console** - noVNC behind DSM's own login, so the console has no LAN presence; optional temporary VNC port with an expiring password
* **Snapshots & scheduling** - offline disk snapshots plus scheduled start, shutdown or snapshot with retention
* **Import & export** - JSON for lossless moves, OVA for Proxmox, ESXi or VirtualBox
* **Coexists with Synology VMM** - never touches its libvirtd or API

> [!NOTE]
> Arc VMM is in beta. Requires DSM 7.x on a Linux 5.x model (`epyc7002`, `epyc7003`, `geminilakenk`, `icelaked`, `r1000nk` or `v1000nk`) with hardware virtualization; IOMMU for passthrough.
> Designed to work flawlessly with the [Arc Custom Kernel](https://github.com/AuxXxilium/arc-custom) (`legacy`).

<sub>📦 Package Center → Community → **Arc VMM**</sub>

<br>

<a id="container"></a>

### <img src="https://img.shields.io/badge/-Container-2496ED?style=flat-square" height="20"> Arc Container &nbsp;<img src="https://img.shields.io/badge/beta-2496ED?style=flat-square" height="18">

A container manager for DSM with its own, current Docker engine - independent of Synology's Container Manager and the Docker version it is stuck on.

<p align="center"><img src="screenshots/arc-container.png" width="600" alt="Arc Container with its containers and apps"></p>

* **Current Docker engine** - Docker's own static builds, updated with the package, so compose v2, the newer mount syntax and buildx just work
* **1-Click apps and game servers** - popular self-hosted apps and dedicated game servers, set up with one click
* **Containers** - create with a guided editor (ports, mounts, environment, devices, limits), start, stop, restart, pause, inspect and remove; change restart policy and limits without recreating
* **Compose projects** - edit, bring up, take down, update and read the logs of a whole stack
* **Images, volumes & networks** - pull with Docker Hub search and tag browser, bridge and macvlan networks, registry sign-in and mirrors
* **Logs & live stats** - filter, follow and download logs; live CPU, memory, network and disk use per container
* **Updates on a schedule** - one-step update for a project or container, plus timed update, start and stop tasks
* **Housekeeping** - disk usage per type with cleanup, a choice of volume for the image store, and backup and restore of projects and settings
* **Coexists with Container Manager** - its own daemon, socket and image store; never touches Synology's

> [!NOTE]
> Arc Container is in beta. Requires DSM 7.x on a Linux 5.x model (`epyc7002`, `epyc7003`, `geminilakenk`, `icelaked`, `r1000nk` or `v1000nk`) and the Arc or Arx Loader. Images and containers are not shared with Container Manager, and both cannot publish the same host port.
> Designed to work flawlessly with the [Arc Custom Kernel](https://github.com/AuxXxilium/arc-custom) (`legacy`).

<sub>📦 Package Center → Community → **Arc Container**</sub>

<br>

<a id="proxy"></a>

### <img src="https://img.shields.io/badge/-Proxy-C026D3?style=flat-square" height="20"> Arc Proxy &nbsp;<img src="https://img.shields.io/badge/beta-C026D3?style=flat-square" height="18">

A reverse proxy for DSM that puts your services and containers under your own hostnames, such as `photos.example.com`, and decides who gets in.

<p align="center"><img src="screenshots/arc-proxy.png" width="600" alt="Arc Proxy overview with its addresses"></p>

* **Works with DSM, not against it** - DSM keeps ports 80 and 443 and all of its services; Arc Proxy adds each host to DSM's own reverse proxy for you
* **Certificates** - use any certificate in DSM's store, or get one from Let's Encrypt, wildcards included, through Cloudflare, deSEC, Hetzner, IONOS or DuckDNS; it is renewed automatically before it expires
* **DSM sign-in in front of any host** - with 2-factor authentication, for everyone with a DSM account, administrators only, or the users and groups you name
* **Access rules** - local network only, allowed and blocked addresses, and allowed and blocked countries
* **Protection** - rate limits per host, and a ban list for addresses with too many refused requests or failed sign-ins
* **Per host settings** - WebSockets, headers, rules for single paths, upload limit, timeout, HSTS and the redirect from http to https
* **Finds your containers** - suggests hosts for the containers of Arc Container and Container Manager
* **Arc apps portal** - one address that opens the Arc apps full screen after a DSM sign-in, with tiles for your other hosts and links
* **Statistics** - requests, errors, blocked requests, traffic and response time per host, and a list of the last requests

> [!NOTE]
> Arc Proxy is in beta. x86-64 only, DSM 7.2 and later, with the Arc or Arx Loader. A hostname works once its DNS entry points to your NAS.

<sub>📦 Package Center → Community → **Arc Proxy**</sub>

<br>

<a id="ai"></a>

### <img src="https://img.shields.io/badge/-AI-6366F1?style=flat-square" height="20"> Arc AI &nbsp;<img src="https://img.shields.io/badge/beta-6366F1?style=flat-square" height="18">

Run large language models on your NAS, accelerated by its GPU, and chat with the big online AI providers - all from one DSM app.

<p align="center"><img src="screenshots/arc-ai.png" width="600" alt="Arc AI overview"></p>

* **Local models with Ollama** - pull from the Ollama library or Hugging Face, then load, unload or delete them from the UI
* **GPU acceleration** - NVIDIA (CUDA), Intel (Vulkan, integrated graphics and Arc cards) and AMD (Vulkan, or ROCm where supported); the Vulkan drivers ship with the package
* **Online providers with your own key** - OpenAI, Anthropic, Google Gemini, Azure OpenAI, Mistral, Groq, OpenRouter, xAI, DeepSeek, Together, Fireworks, Perplexity, Cerebras, Cohere and Hugging Face
* **Custom endpoints** - as many as you like, speaking OpenAI-compatible (LM Studio, vLLM, LocalAI, llama.cpp, LiteLLM), Anthropic, Gemini or Ollama on another machine
* **One chat for everything** - streaming answers, folded reasoning, Markdown and code, a system prompt per chat, and conversations saved on the NAS
* **Files, images and web search** - attach text files, PDFs and images; switch on web search per chat through a built-in SearXNG, your own SearXNG or the Brave Search API, with sources listed in the answer
* **Universal API** - one endpoint on the NAS for every local and online model, speaking both OpenAI's and Ollama's API behind Arc AI's own access tokens, so apps like Open WebUI or Home Assistant never hold your provider keys
* **Acceleration check** - checks kernel driver, engine backend and userspace for every GPU and names whatever is missing

> [!NOTE]
> Arc AI is in beta. x86-64 only, DSM 7.2 and later. NVIDIA acceleration needs the [Syno NVIDIA Driver](#nvidia) package. Conversations with local models never leave the NAS.

<sub>📦 Package Center → Community → **Arc AI**</sub>

<br>

<a id="nvidia"></a>

### <img src="https://img.shields.io/badge/-NVIDIA-76B900?style=flat-square" height="20"> Syno NVIDIA Driver

Run a real NVIDIA GPU on your NAS - install the driver from DSM and pass it into Docker.

<p align="center"><img src="screenshots/nvidia.png" width="600" alt="NVIDIA Driver app with a Quadro P4000"></p>

**Linux 5.x only** - needs one of the platforms `epyc7002`, `epyc7003`, `geminilakenk`, `icelaked`, `r1000nk` or `v1000nk`. It does not install on Linux 4.x platforms.

* **Installs as a normal DSM package** - a small `.spk` that fetches the driver on demand instead of bundling it
* **Pick and switch versions from a UI** - its own web UI plus a tab in Arc Control; install, start, stop, switch or remove without SSH
* **Driver branches** - 595.x, 580.x and 470.x with a recommendation per GPU from a built-in compatibility table; on the Arc Custom Kernel, 580.x also for Maxwell, Pascal and Volta cards
* **Platform support** - DSM 7.2+ on epyc7002, v1000nk, r1000nk and geminilakenk, DSM 7.4 on epyc7003 and icelaked; modules are compiled per platform
* **Stock or Arc kernel** - every driver is built for Synology's stock kernel and for the Arc Custom Kernel, and the package installs the one matching the kernel you boot; a new custom kernel needs drivers built for it, so update the loader and the package together
* **Full CUDA / NVENC / NVDEC userspace** - including `nvidia-smi`, persistence mode and automatic device node creation
* **Docker & Container Manager GPU support** - optional NVIDIA Container Toolkit layer that registers the `nvidia` runtime and re-asserts it after updates
* **Optional NVENC ffmpeg layer** - a jellyfin-ffmpeg build pinned to the driver's NVENC API

> [!NOTE]
> Physical / passthrough GPUs only - no vGPU and no license server.

<sub>📦 Package Center → Community → **NVIDIA Driver**</sub>

<br>

<a id="vcrt"></a>

### <img src="https://img.shields.io/badge/-VCRT-8B5CF6?style=flat-square" height="20"> Video Compute Runtime (VCRT)

A modern, fully hardware-accelerated FFmpeg for DSM - Intel Quick Sync, AMD VCN and NVIDIA NVENC in one package.

<p align="center"><img src="screenshots/vcrt.png" width="600" alt="Video Compute Runtime on an Intel Wildcat Lake GPU"></p>

* **Its own DSM app** - shows the FFmpeg version, the detected GPU, its acceleration methods, encoders and decoders, and converts videos in the background, by hand or automatically
* **A current FFmpeg for DSM** - installs *alongside* DSM and never patches or replaces Synology's own ffmpeg
* **Intel Quick Sync & VAAPI** - iHD and i965 drivers, Media Driver, oneVPL and OpenCL, with a legacy fallback so Gen8–Gen11 (Skylake → Ice Lake, Gemini Lake, Jasper Lake) get QSV too
* **AMD acceleration** - Mesa radeonsi VAAPI with VCN decode *and* encode, RADV Vulkan and AMF, covering Polaris through RDNA 4, including Ryzen integrated graphics
* **NVIDIA NVENC / NVDEC / CUDA** - compiled in, working through the NVIDIA driver package
* **Split into base + vendor packages** - download only the driver stack your hardware needs; either side updates independently
* **Broad codec coverage** - H.264, HEVC, AV1 (dav1d/SVT-AV1/libaom), VP8/VP9, VVC, AAC, Opus, FLAC, JPEG XL, WebP, plus subtitles, tone mapping, VMAF and SRT/RIST/RTMP streaming
* **~100 Jellyfin patches** - tone mapping, Dolby Vision and HDR10+ handling, CUDA/OpenCL/VAAPI/QSV filters
* **GPU diagnostics included** - `vainfo`, `vulkaninfo`, `clinfo` and render node permission setup

> [!NOTE]
> Hardware acceleration is x86-64 only. VCRT installs binaries you can point any app or script at.

<sub>📦 Package Center → Community → **Video Compute Runtime**, plus **- Intel** or **- AMD** for your GPU</sub>

<br>

<h2 align="center">🧩 Other Projects</h2>

<p align="center"><b>Standalone projects that are not directly related to Arc, Arx or DSM.</b></p>

<br>

<a id="ignis"></a>

### <img src="https://img.shields.io/badge/-Ignis_HV-EA580C?style=flat-square" height="20"> Ignis HV

An all-in-one hypervisor for your own x86-64 PC or server - virtual machines, containers and apps, installed once and managed from the browser.

<p align="center"><img src="screenshots/ignis.png" width="720" alt="Ignis HV with the list of virtual machines"></p>

* **Assistant** - short wizards in plain words for the apps you want, the network for your machines, email, safe sign-in and nightly snapshots, and one for every app
* **Router for your home network** - internet port, home network, DHCP, DNS (AdGuard Home) and firewall in four steps with Undo, plus Wake-on-LAN from the device list, service uplinks and a routing table
* **Virtual machines** - Windows and Linux with TPM 2.0 and Secure Boot, a screen in the browser, snapshots, scheduled backups, import from ESXi, Hyper-V, VirtualBox or `.ova`, and passthrough for GPUs, NICs, controllers, USB and whole disks
* **Containers** - Docker and compose projects with logs, live usage and updates that roll back if they fail
* **Storage and the host** - system on one disk or a mirror, data on software RAID, encryption, disk health checks, live monitoring and history, and several hosts linked into one interface
* **Apps from the Extensions tab** - network shares, Drive, Photos, Video and Audio Station, Surveillance, Web Station, VPN, passwords, smart home, game servers, AI and more, each updated on its own
* **DSM machines** - an app that sets up DSM virtual machines with the Arx loader and keeps the loader up to date
* **Safe updates** - the system is replaced as a whole and the previous version stays in the boot menu, while machines, containers and app data are never touched

> [!WARNING]
> Ignis HV is a complete system that installs to the machine's own disks and **erases every disk you select** for it. It does not run alongside another operating system.

<sub><a href="https://github.com/AuxXxilium/ignis-hv">Repository</a> ·
<a href="https://github.com/AuxXxilium/ignis-hv/releases/latest">Download</a></sub>

<br>

<a id="ignis-dx"></a>

### <img src="https://img.shields.io/badge/-Ignis_DX-B91C1C?style=flat-square" height="20"> Ignis DX

A desktop system for your own PC, built on the core of Ignis - a real desktop drawn on the machine's own screen, in the look of Ignis. This is a preview of what is being built, there is nothing to download yet.

<p align="center"><img src="screenshots/ignis-dx.png" width="720" alt="Ignis DX desktop with the Software window"></p>

* **A real desktop** - windows, start menu, notifications, files and quick settings, light on memory and quick to start
* **Programs from one place** - the Software window installs and updates apps from Flathub, a large, open store for Linux programs
* **Your data stays yours** - every app from Flathub runs in an environment of its own, apart from the system and from other apps. It sees only what it has been allowed, not simply all your files; you see these rights before you install it and can take them back, and removing an app leaves the system as it was
* **Windows games and programs** - through Proton, in a room of their own that sees none of your files
* **Works with Ignis HV** - your Ignis HV systems are found and opened from the desktop

<br>

<a id="nova"></a>

### <img src="https://img.shields.io/badge/-Nova-7C3AED?style=flat-square" height="20"> Space Nova

A browser space strategy game - grow your planets, research technology, build fleets and explore an uncharted 3D galaxy where every world is revealed only when a fleet first reaches it.

<p align="center"><img src="screenshots/nova.png" width="720" alt="Space Nova planet overview"></p>

* **Build up your planets** - mines, energy, population, water and food, with production and queues at a glance
* **Research and shipyard** - technologies that count on every planet, and warships, civil and exploration ships
* **A 3D galaxy to chart** - every planet starts undiscovered; send probes to find free worlds, other empires, pirate havens, derelicts and anomalies
* **Fleets and combat** - spy, transport, colonize, attack and intercept, plus expeditions into deep space
* **Play together** - clans with shared star charts, rankings and messages between commanders
* **Player guides** - a beginner's guide and in-depth guides for planets, buildings, research, ships, defenses, combat and exploration

<sub><a href="https://github.com/AuxXxilium/nova">Repository &amp; guides</a></sub>

<br>

<a id="empire"></a>

### <img src="https://img.shields.io/badge/-Empire-B45309?style=flat-square" height="20"> Empire Nova

A medieval real-time strategy game for the browser, in 3D - found a town, build an economy, raise an army and win the land, with friends or against AI rulers. It is in development and not open to everybody yet.

<p align="center"><img src="screenshots/empire-nova.png" width="720" alt="Empire Nova: a harbour town and a walled city by the sea"></p>

* **Matches with friends** - up to eight realms, people and AI rulers in any mix; an invitation code is all it takes, on a PC or on a phone
* **Ten peoples** - each with its own units, strengths and building style, from knights and seafarers to elephants and rockets
* **An economy that works by itself** - villagers find their work, chains lead from the field to the bakery and from the mine to the armory
* **Armies and heroes** - infantry, cavalry, archers, mages, siege engines and ships, healers, four heroes, walls and towers
* **Elite units and missionaries** - two elite units for every people, each with an ability of its own, and missionaries who win over the units and buildings of others, if luck is with them
* **Day, night and seasons** - wandering shadows and lit windows at night, weather, and a winter that wants firewood and full stores; wells help houses and fields
* **A living world** - wild animals, barbarians, pirates, dungeons and old places to hold
* **Easy to follow** - marks over buildings show open research and problems, a list shows what is running, and what is missing stands in red
* **Many ways to win** - defeat the others, build a wonder or collect the most points, alone or as a team
* **Five languages** - English, German, French, Spanish and Russian, with a short tutorial and a practice match

<br>

<a id="zeiterfassung"></a>

### <img src="https://img.shields.io/badge/-Zeiterfassung-F59E0B?style=flat-square" height="20"> Zeiterfassung

Time tracking, jobs and work reports for trade businesses - in the browser on the desktop and on the phone, where it installs like an app and keeps working offline. The interface is in German.

<p align="center"><img src="screenshots/zeiterfassung.png" width="720" alt="Zeiterfassung start page with time clock and open jobs"></p>

* **Time clock** - clock in, pause and clock out, optionally with location; a month view per day with vacation, sick days and public holidays of every German state
* **Overtime and monthly report** - an overtime account with history and payouts, and a monthly PDF in the layout of the DATEV working-time template, ready to send to payroll
* **Jobs and calendar** - open jobs with dates spanning days or weeks, assigned to a worker or to everyone, alongside vacation and training in one calendar
* **Work reports** - who worked where and how long, the work done, materials (typed, from a catalogue or as a straightened photo of a handwritten list), photos and signature, as a PDF or by e-mail
* **Customers, stock and lists** - a customer file that fills itself, stock levels with reorder PDFs, and custom keyword lists such as maintenance with due dates per customer
* **Roles and audit log** - employees, a boss and administrators, visible areas per user, and every change logged with who, when and what
* **One file to run** - a single Linux binary behind nginx, Apache or Plesk; SQLite built in, MySQL/MariaDB optional

<sub><a href="https://github.com/AuxXxilium/zeiterfassung">Repository &amp; guide</a> ·
<a href="https://github.com/AuxXxilium/zeiterfassung/blob/main/INSTALLATION.md">Installation</a> ·
<a href="https://github.com/AuxXxilium/zeiterfassung/releases/latest">Download</a></sub>

<br>

<a id="one-ui"></a>

### <img src="https://img.shields.io/badge/-One_UI-DB2777?style=flat-square" height="20"> One UI

A UI to rule them all - the same cards, buttons, colours and dark mode for every Arc app, so moving between them feels like using one product.

<p align="center"><img src="screenshots/one-ui.png" width="720" alt="One UI overview in dark mode"></p>

* **Two ways to use it** - a Tailwind preset with ready-made Preact components, or one CSS file and a small script for plain HTML with no build step; both look the same and share their settings
* **Light, dark, colour and glass** - one appearance menu for light or dark, solid or glass surfaces, and five highlight colours (Red, Blue, Amber, Graphite, Pastel Green), remembered in the browser
* **Ready-made layout** - `AppShell` with a sidebar that folds away on a phone, page headers, cards, tabs, tiles, buttons, status badges, form fields, modals, notices, progress bars and tables
* **Status colours that stay put** - green always means good and red always means a problem, whatever the highlight colour
* **App icons** - one script turns a flat icon into the frosted, frosted 3D or glyph 3D style the Arc apps use, keeping the symbol pixel for pixel
* **Live demo** - every element with sample content, in light, dark and glass

> [!NOTE]
> GPL-3.0. Every use, in full or in part, must credit [AuxXxilium](https://github.com/AuxXxilium) (development) and [Fulcrum](https://github.com/FulcrumCode) (theme and design) where users can see it; `AppShell` and `<Credits />` already do.

<sub><a href="https://github.com/AuxXxilium/one-ui">Repository</a> ·
<a href="https://auxxxilium.github.io/one-ui/demo/">Live demo</a></sub>

## 🧰 More from the Arc Project

[**Arc Loader Beta**](https://github.com/AuxXxilium/arc-beta)<br>Beta releases of the Arc Loader

[**Arc Utilities**](https://github.com/AuxXxilium/arc-utils)<br>Tools to install, patch and activate DSM apps on Xpenology

[**Documentation**](https://xpenology.tech/documentation)<br>Read this first

## ⬇️ Downloads

<a href="https://github.com/AuxXxilium/arc/releases/latest"><img src="screenshots/badges/arc-small.svg" alt="Arc"></a> ![Release](https://img.shields.io/github/v/release/AuxXxilium/arc?sort=date&display_name=release&style=flat-square&logo=github&label=) ![Downloads](https://img.shields.io/github/downloads/AuxXxilium/arc/total?style=flat-square&logo=github&label=)

<a href="https://github.com/AuxXxilium/arc-beta/releases/latest"><img src="screenshots/badges/arc-beta-small.svg" alt="Arc Beta"></a> ![Release](https://img.shields.io/github/v/release/AuxXxilium/arc-beta?sort=date&display_name=release&style=flat-square&logo=github&label=) ![Downloads](https://img.shields.io/github/downloads/AuxXxilium/arc-beta/total?style=flat-square&logo=github&label=)

<a href="https://github.com/AuxXxilium/arx/releases/latest"><img src="screenshots/badges/arx-small.svg" alt="Arx"></a> ![Release](https://img.shields.io/github/v/release/AuxXxilium/arx?sort=date&display_name=release&style=flat-square&logo=github&label=) ![Downloads](https://img.shields.io/github/downloads/AuxXxilium/arx/total?style=flat-square&logo=github&label=)

<a href="https://github.com/AuxXxilium/arc-flash/releases/latest"><img src="screenshots/badges/flash-small.svg" alt="Flash"></a> ![Release](https://img.shields.io/github/v/release/AuxXxilium/arc-flash?sort=date&display_name=release&style=flat-square&logo=github&label=) ![Downloads](https://img.shields.io/github/downloads/AuxXxilium/arc-flash/total?style=flat-square&logo=github&label=)

<a href="https://github.com/AuxXxilium/ignis-hv/releases/latest"><img src="screenshots/badges/ignis-small.svg" alt="Ignis HV"></a> ![Release](https://img.shields.io/github/v/release/AuxXxilium/ignis-hv?sort=date&display_name=release&style=flat-square&logo=github&label=) ![Downloads](https://img.shields.io/github/downloads/AuxXxilium/ignis-hv/total?style=flat-square&logo=github&label=)

Write the loader image to a USB stick with **[Arc/Arx Flash](https://github.com/AuxXxilium/arc-flash/releases/latest)** *(recommended)*, [Rufus](https://rufus.ie) or [balenaEtcher](https://etcher.balena.io). Only Arc/Arx Flash can also update a loader stick and keep its settings.

## 💬 Social & GitHub

<div align="center">

[![Stars](https://img.shields.io/github/stars/AuxXxilium/arc?style=for-the-badge&logo=github)](https://github.com/AuxXxilium/arc)
[![nDesk](https://img.shields.io/badge/help_%26_community-nDesk-0D9488?style=for-the-badge)](https://ndesk.xpenology.tech)

</div>
