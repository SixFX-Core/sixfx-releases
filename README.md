<p align="center">
  <img src="./.github/assets/banner.png" alt="SixFX Official Releases & Update Distribution" width="100%" />
</p>

<h1 align="center">SixFX Official Releases</h1>

<p align="center">
  <strong>Public binary distribution & update manifest hub powering SixFX Launcher auto-updates and Dedicated Server artifacts.</strong>
</p>

<p align="center">
  <a href="https://github.com/SixFX-Core/sixfx-releases/releases"><img src="https://img.shields.io/github/v/release/SixFX-Core/sixfx-releases?style=for-the-badge&color=ff2e93&label=Latest_Release" alt="Latest Release" /></a>
  <img src="https://img.shields.io/badge/Platform-Windows_x64-0078D6?style=for-the-badge&logo=windows&logoColor=white" alt="Windows x64" />
  <img src="https://img.shields.io/badge/Integrity-SHA--256_Verified-2ea44f?style=for-the-badge" alt="SHA-256 Verified" />
  <img src="https://img.shields.io/badge/Visibility-Public_Distribution-00d2ff?style=for-the-badge" alt="Public" />
</p>

<p align="center">
  <a href="https://sixfx.net">Official Website</a> •
  <a href="https://download.sixfx.net">Download Launcher</a> •
  <a href="https://portal.sixfx.net">Create a Server</a> •
  <a href="https://docs.sixfx.net">Documentation</a> •
  <a href="https://discord.gg/gCMhjYWedC">Discord Community</a>
</p>

---

## Overview

**`SixFX-Core/sixfx-releases`** is the official public distribution repository for compiled **SixFX** binaries, installers, and signed integrity manifests.

> **Note:** This repository contains **compiled release artifacts only** — no private source code is stored here. All builds are verified with SHA-256 checksums before publication.

---

## Official Download Endpoints

| Component | Endpoint / Tag Format | Description |
| :--- | :--- | :--- |
| **SixFX Launcher (Windows x64)** | [`https://download.sixfx.net`](https://download.sixfx.net) (`vX.Y.Z`) | Desktop client, server browser, embedded NUI runtime, and automatic updater. |
| **SixFX Dedicated Server** | `server-vX.Y.Z` ([Releases](https://github.com/SixFX-Core/sixfx-releases/releases)) | Authoritative OneSync v5 server (`SixFXServer.exe`) + Lua 5.4 runtime + Web Panel (`:40120`). |
| **Launcher Update Manifest** | `https://updates.sixfx.net/manifest.json` | Machine-readable latest client version, download URL, and SHA-256 hash. |
| **Server Artifact Manifest** | `https://updates.sixfx.net/server-manifest.json` | Machine-readable latest dedicated server version for automatic update alerts in the Server Panel. |

---

## How Automatic Updates Work

1. **Players (SixFX Launcher):** On startup, the launcher queries `https://updates.sixfx.net/manifest.json`, compares versions, downloads the verified package from this repository, validates the SHA-256 hash, and updates seamlessly.
2. **Server Owners (SixFX Server Panel):** `SixFXServer.exe` checks `https://updates.sixfx.net/server-manifest.json` and displays an in-panel update notification whenever a newer OneSync server artifact is published.

---

## Quick Start for Server Owners

1. Register your server and obtain a license key at **[portal.sixfx.net](https://portal.sixfx.net)**.
2. Download the latest **`SixFXServer-win64.zip`** from the [Releases](https://github.com/SixFX-Core/sixfx-releases/releases) page.
3. Extract the archive and run **`SixFXServer.exe`** — the built-in Setup Wizard opens automatically at `http://localhost:40120` to configure your `server.cfg`, license key, and default resources.
4. For detailed guides, scripting docs, and troubleshooting, visit **[docs.sixfx.net](https://docs.sixfx.net)**.

---

## Support & Community

- **Official Discord:** [discord.gg/gCMhjYWedC](https://discord.gg/gCMhjYWedC)
- **Documentation:** [docs.sixfx.net](https://docs.sixfx.net)
- **Website:** [sixfx.net](https://sixfx.net)

---

<p align="center">
  <sub>© 2026 SixFX. All rights reserved. SixFX is an independent project, not affiliated with or endorsed by Rockstar Games or Take-Two Interactive.</sub>
</p>
