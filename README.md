<div align="center">

# Topper

**Move your SAP Cloud Integration content from one tenant to another — see the result first, then move it in one go.**

[![Download](https://img.shields.io/github/v/release/bung-dev/topper-releases?include_prereleases&style=for-the-badge&label=Download&color=1D4ED8)](https://github.com/bung-dev/topper-releases/releases)

Windows 10 · 11 &nbsp;|&nbsp; Free to install, no admin rights &nbsp;|&nbsp; Updates itself

**English** · [한국어](README.ko.md)

</div>

---

## What is Topper?

If you build integrations in **SAP Integration Suite (Cloud Integration)**, you know the routine: something is finished in DEV, and now it has to go to QA, then to production. Doing that by hand means exporting and importing each iFlow, mapping and script one by one, fixing settings, deploying, and hoping nothing was missed.

**Topper does that move for you.** You choose where the content comes from, where it goes and what to take. Topper shows you what will change, moves everything in one run, and tells you exactly how each item went.

## Who is it for?

- **Integration developers and operators** who regularly move packages between DEV, QA and PRD.
- Anyone who wants **fewer manual steps** and a **clear record** of what was moved and when.

## What you can do

- **Connect your tenants** — add each tenant once with its service key. The key is stored safely in Windows, not in a file.
- **Browse everything quickly** — see all packages and their content in one list, with search.
- **Preview before you move** — check what will be new, what will change and what stays the same. Nothing is touched in the target yet.
- **Move in one run** — move whole packages or just the items you pick, and deploy them if you want.
- **See every result** — each item shows whether it succeeded or needs attention, and you can retry only the ones that failed.
- **Keep a history** — every move is recorded, so you can always look back at what happened.
- **Save your usual routes** — store "DEV → QA" or "QA → PRD" once and reuse it.
- **Get notified** — Windows tells you when a long move finishes while you're doing something else.

## Safe by default

- Topper starts in **read-only mode**: it won't change a tenant until you turn that off.
- A real move **always asks for confirmation** first.
- Your data stays **on your own PC**. There is no Topper server and no account to create.

## Get started

1. Go to **[Releases](https://github.com/bung-dev/topper-releases/releases)** and download **`TopperApp-stable-Setup.exe`**.
   Want to try new features early? Download **`TopperApp-beta-Setup.exe`** from a release marked *Pre-release* instead.
2. Run it. Topper installs in a few seconds. You'll find **Topper** in the Start menu and on your desktop.
3. Add your source and target tenants, and you're ready to go.

> **Windows may show a "Windows protected your PC" message**, because Topper is a new app that Windows doesn't recognize yet.
> Click **More info**, then **Run anyway**.

## Updates

You don't need to download Topper again. When a new version is available, a **새 버전** (new version) badge appears at the top of the window:

- **다시 시작** (Restart) — update now.
- **닫을 때 설치** (Install on close) — update the next time you close Topper.

Your data is backed up automatically before every update, and Topper only installs updates that are verified as genuine.

## Uninstall

Go to **Windows Settings → Apps → Installed apps**, find **Topper** and choose **Uninstall**.
Your tenants, history and settings are kept, so if you install Topper again, everything is still there.

## Good to know

- The app is currently in Korean.
- Topper needs a network connection to your SAP tenants. Checking for updates also needs access to GitHub.

---

<sub>Topper is an independent project and is not affiliated with, endorsed by or sponsored by SAP SE. SAP, SAP Integration Suite and SAP Cloud Integration are trademarks of SAP SE.</sub>
