## Hi, I'm Itznan 👋

<!--
**itznan/itznan** is a ✨ _special_ ✨ repository because its `README.md` (this file) appears on your GitHub profile.

Here are some ideas to get you started:

- 🔭 I’m currently working on ...
- 🌱 I’m currently learning ...
- 👯 I’m looking to collaborate on ...
- 🤔 I’m looking for help with ...
- 💬 Ask me about ...
- 📫 How to reach me: ...
- 😄 Pronouns: ...
- ⚡ Fun fact: ...
-->

Computer Science & Engineering (AI) Student from Rajkot, Gujarat  
Systems & Native Software Engineer | Rajkot, India  
Building low-level hardware utilities, Linux systems software, and developer tooling with AI-assisted architectures.

Currently working on: **Linux systems, low-level tooling & kernel utilities**

---

## Some things I've built

**netswitch**  
A minimal Windows 11 desktop and system tray utility built with Rust, Tauri v2, and vanilla ES modules to inspect network adapters and control active internet routes. Enumerates interfaces via WMI (`MSFT_NetAdapter`) and Win32 IP Helper (`GetBestInterfaceEx`), switches default traffic priorities with `SetIpInterfaceEntry`, toggles adapter states, renews DHCP leases, flushes DNS caches, and streams live Ookla Speedtest CLI metrics.  
Explore on [GitHub](https://github.com/itznan/netswitch)

**prism-mcp**  
A local stdio Model Context Protocol (MCP) server for Prism Launcher built in TypeScript on Node 20+. Implements `FileAdapter`, `CliAdapter`, and `WebAdapter` to manage instances, mods, resource/shader/data packs, worlds (`level.dat`), logs, `.mrpack` exports, and detached launches, plus Modrinth v2 and `meta.prismlauncher.org` lookups with SHA-512/SHA-1 verification.  
Explore on [GitHub](https://github.com/itznan/prism-mcp)

**metrowin**  
A Windows YouTube Music client featuring a native WebView2 Dynamic Island overlay (`MetroWinIsland` via `tao` + `wry`) backed by a Rust host (`metro-host`) adapted from Metrolist over NDJSON-RPC. Includes a morphing player with cover-art caching and global media shortcuts, `MetroDb` SQLite persistence for queues/history/liked tracks, synced LRC lyrics, and local `yt-dlp` audio caching.  
Explore on [GitHub](https://github.com/itznan/metrowin)

**comix-downloader**  
A Python CLI and local FastAPI server for Comix mirrors (`comix.li`, `comix.st`, `comix.ws`) featuring interactive search, trending feeds, and account reading-list sync. Supports scanlation group selection, high-speed `aria2c` and multithreaded image fetching, `ComicInfo.xml` metadata and cover embedding, and automated compilation into `.cbz`, `.epub`, and `.pdf` archives.  
Explore on [GitHub](https://github.com/itznan/comix-downloader)

**EverythingMoeAPI**  
An unofficial stateless Python scraper client and FastAPI web service for [everythingmoe.com](https://everythingmoe.com/) with Pydantic-validated JSON schemas. Exposes endpoints for 26+ ranked categories, tag/genre filtering, mirror and review lookups, guides, community discussion threads, `/graveyard` dead-site tracking, and 2,500+ historical changelogs.  
Explore on [GitHub](https://github.com/itznan/EverythingMoeAPI)

**mind-metric**  
A zero-shot, privacy-first student retention analytics platform built with Python, Node.js, Plotly, and local Ollama (`qwen2.5:3b`) for HacXLerate 2026. Combines deterministic behavioral rules with local LLM reasoning for explainable dropout risk scoring, longitudinal academic velocity timelines, cohort vulnerability views, and real-time student surveys with zero custom training or cloud PII exposure.  
Explore on [GitHub](https://github.com/itznan/mind-metric)

**nanaccel**  
A lightweight, high-performance GPU-accelerated video decoder, encoder, and shader processing engine built in Rust. Leverages pure Direct3D 11 / DXGI Desktop Duplication and NVIDIA NVDEC/NVENC hardware pipelines for zero-copy processing, dynamic runtime HLSL pixel shader injection, 60 FPS real-time desktop recording, and native audio DSP.  
Explore on [GitHub](https://github.com/itznan/nanaccel)

**dspd**  
A fast, safe, single-binary disk benchmarking and storage telemetry suite for Windows, written in Rust. Features dual asynchronous storage engines utilizing native Win32 I/O Completion Ports (IOCP) and Windows 11 `IoRing` kernel ring buffers, unbuffered page-aligned direct I/O, NVMe SMART thermal health polling, and pseudo-SLC cache cliff analysis.  
Explore on [GitHub](https://github.com/itznan/dspd)

**stash**  
A minimalist, 100% offline personal finance, dual-wallet, and peer-to-peer loan tracker for Android built with Jetpack Compose and Material 3 (Monet dynamic theming). Operates with zero internet permissions for total privacy, featuring dual-wallet tracking (Bank/UPI vs. Cash), P2P loan management with direct communication shortcuts, 120Hz LTPO display optimizations, and biometric security.  
Explore on [GitHub](https://github.com/itznan/stash)

**obs-mcp**  
An enhanced Model Context Protocol (MCP) server for OBS Studio with 100% OBS WebSocket v5 protocol parity. Implements atomic batch macros (`RequestBatch` OpCode 8/9), real-time 100-event circular ring buffering, native multimodal ImageContent vision inspection, production safety guardrails, dynamic tool filtering, and consolidated compound tools in TypeScript and Python.  
Explore on [GitHub](https://github.com/itznan/obs-mcp)

**naantree**  
A modular multi-agent coordination protocol and CLI for autonomous AI coding agents collaborating in the same repository and branch. Implements atomic agent lifecycle management, collision-free recursive path claims, serialized commits with atomic git locks, peer review gates, structured messaging, and zero-token-waste event waiting.  
Explore on [GitHub](https://github.com/itznan/naantree)

**comixapi**  
A high-performance FastAPI REST API & scraper service for Comix mirrors (`comix.li`, `comix.st`, `comix.ws`), ready for Docker deployment. Uses an embedded Node.js VM bridge (`comix_signer.js`) for request signing and `x-enc` payload decryption, SSRF-hardened CORS/CORP `/api/image` proxies, user-supplied cookie session support, SFW filtering, and automated format compilers (`.cbz` with `ComicInfo.xml`, `.epub`, `.pdf`).  
Explore on [GitHub](https://github.com/itznan/comixapi)

**fanrgbmpgb550**  
A zero-overhead, native Rust CLI lighting and motherboard controller for MSI MPG B550 Gaming Plus motherboards and Gigabyte RTX 3060 Ti GPUs. Bypasses bloated vendor software through direct USB HID (`0x52`) feature reports and NVAPI I2C probes, strictly writes to volatile RAM to prevent EEPROM flash wear, and features a real-time WASAPI sub-bass audio visualizer.  
Explore on [GitHub](https://github.com/itznan/fanrgbmpgb550)

**pankha**  
A unified hardware fan control and telemetry application designed specifically for 64-bit systems. Consolidates disparate cooling channels (motherboard Super I/O, CPU AIO pumps, and GPU fans) into a centralized, low-latency control interface with automated duty-cycle calibration, dynamic custom curves, and failsafe thermal cutoffs.  
Explore on [GitHub](https://github.com/itznan/pankha)

**wincallnotifier**  
A lightweight, 100% offline desktop and system tray application written entirely in Rust. Monitors incoming Android 15 phone call states via USB and ADB shell transports without requiring any APK installed on the phone, delivering native toast notifications with zero cloud reliance.  
Explore on [GitHub](https://github.com/itznan/wincallnotifier)

**locsim**  
A universal, cross-platform location simulator written in 100% safe Rust (published on [crates.io](https://crates.io/crates/locsim)). Seamlessly simulates device coordinates, altitude, accuracy, speed, and heading across Linux, Windows, Android emulators, iOS simulators, and headless browsers with a single unified CLI.  
Explore on [GitHub](https://github.com/itznan/locsim)

---

## Interests

- High-performance systems and software
- Everything I don't know

---

## Tech Stack

- **Languages:** Rust, Go, Python, C/C++, C#, TypeScript, JavaScript, Kotlin, SQL, Bash
- **Systems & Hardware:** Linux (POSIX, sysfs, systemd), Win32 API, WMI / IP Helper, IOCP / IoRing, DirectX 11 / DXGI, NVENC / NVDEC, WASAPI, Android ADB, Super I/O & SMBus, HID / Hardware I/O
- **Frameworks & Web:** Tauri, WebView2, FastAPI, Node.js, React, Tailwind CSS, Jetpack Compose, REST APIs
- **Tooling & Workflows:** Git, Linux/Bash, Docker, PowerShell, Model Context Protocol (MCP), AI agent orchestration & prompt architecture

---

## Contribution-eating snake

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/itznan/itznan/output/github-snake-dark.svg">
  <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/itznan/itznan/output/github-snake.svg">
  <img alt="github contribution grid snake animation" src="https://raw.githubusercontent.com/itznan/itznan/output/github-snake.svg">
</picture>

---

<p align="center">
  <a href="https://itznan.tech/">Website</a> •
  <a href="https://github.com/itznan">GitHub</a> •
  <a href="mailto:vishalxnan@gmail.com">Email</a> •
  <span>Discord: @itznan</span>
</p>
