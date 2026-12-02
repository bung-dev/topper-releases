<div align="center">

<img src="https://img.shields.io/badge/Topper-releases-1D4ED8?style=for-the-badge" alt="Topper releases">

# Topper Releases

**Downloads and update feed for Topper — the Windows desktop app that moves SAP Cloud Integration packages between tenants.**

[![Latest release](https://img.shields.io/github/v/release/bung-dev/topper-releases?include_prereleases&style=flat-square&label=latest)](https://github.com/bung-dev/topper-releases/releases)
[![Platform](https://img.shields.io/badge/platform-Windows%2010%20%7C%2011%20x64-0078D4?style=flat-square&logo=windows)](#requirements)
[![Signed feed](https://img.shields.io/badge/update%20feed-Ed25519%20signed-16A34A?style=flat-square)](#how-updates-work)

**English** · [한국어](README.ko.md)

</div>

---

This repository only hosts **release files**. Each release is built, packaged and signed automatically from the Topper source; nothing here is edited by hand.

## Download

Open **[Releases](https://github.com/bung-dev/topper-releases/releases)** and pick a version.

| Channel | Tag | Installer | For |
|---|---|---|---|
| **Stable** | `v<x.y.z>` | `TopperApp-stable-Setup.exe` | Everyday use |
| **Beta** | `v<x.y.z>-beta.<n>` (pre-release) | `TopperApp-beta-Setup.exe` | Trying new versions early |

An app installed from one channel only receives updates from that same channel.

## Install

1. Download the `Setup.exe` of the channel you want and run it.
2. Topper installs for **your Windows user only** — no administrator rights needed — and adds **Topper** to the Start menu and desktop.

> **Windows SmartScreen** may warn about an unrecognized app, because the installer is not code-signed yet.
> Choose **More info → Run anyway** to continue.

| What | Where |
|---|---|
| App | `%LOCALAPPDATA%\TopperApp` |
| Your data (tenants, history, settings) | `%LOCALAPPDATA%\Topper` |
| Backups made before each update | `%LOCALAPPDATA%\Topper\backups` (newest 3 kept) |
| Tenant service keys | Windows Credential Manager |

## How updates work

```mermaid
sequenceDiagram
    participant App as Topper (installed)
    participant Repo as topper-releases
    App->>Repo: releases.<channel>.json + .sig
    App->>App: Verify the Ed25519 signature<br>with the key built into the app
    alt signature valid
        App->>Repo: Download the new package
        App->>App: Check the package SHA-256<br>against the signed list
        App-->>App: Show "새 버전 x.y.z" (new version)
    else signature missing or invalid
        App-->>App: Ignore the release, install nothing
    end
```

- Topper checks for a new version once after it starts, or when you press **업데이트 확인** (Check for updates) in Settings.
- The version list of every release is **signed with Ed25519**. The app trusts a list only if its signature matches the public key built into the app, and each package must match the SHA-256 in that signed list.
- When a new version is ready, a chip appears in the top bar. Choose **다시 시작** (Restart) to install it now, or **닫을 때 설치** (Install on close) to install it the next time you close Topper.
- Before installing, Topper **backs up its database**. If the backup fails, the update is not installed.

## What's in a release

| File | Purpose |
|---|---|
| `TopperApp-<channel>-Setup.exe` | Installer |
| `TopperApp-<channel>-Portable.zip` | Portable copy (no install) |
| `TopperApp-<version>-<channel>-full.nupkg` | Full update package |
| `releases.<channel>.json` | Version list read by the app |
| `releases.<channel>.json.sig` | Ed25519 signature of the version list |
| `RELEASES-<channel>`, `assets.<channel>.json` | Packaging metadata |

## Uninstall

Remove **Topper** from **Settings → Apps → Installed apps**.
The app folder is removed; your data in `%LOCALAPPDATA%\Topper` is kept, so a later install picks up where you left off. Delete that folder yourself if you want a clean slate.

## Requirements

- Windows 10 or 11, x64
- Network access to your SAP Cloud Integration tenants and to GitHub (for updates)

---

<sub>Topper is an independent project and is not affiliated with, endorsed by or sponsored by SAP SE. SAP, SAP Integration Suite and SAP Cloud Integration are trademarks of SAP SE.</sub>
