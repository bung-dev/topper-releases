<p align="center">
  <img src="assets/banner.png" alt="Topper" width="100%">
</p>

<h3 align="center">Move SAP Cloud Integration content between tenants.<br>See every change before it is written.</h3>

<p align="center">
  <a href="https://github.com/bung-dev/topper-releases/releases"><img src="https://img.shields.io/github/v/release/bung-dev/topper-releases?include_prereleases&sort=semver&filter=v*&label=release" alt="Latest release"></a>
  <img src="https://img.shields.io/badge/Windows-10%20%7C%2011-0078D4" alt="Windows 10 and 11">
  <img src="https://img.shields.io/badge/Linux-beta-E95420" alt="Linux (beta)">
  <img src="https://img.shields.io/badge/runs-locally%2C%20no%20account-22C55E" alt="Runs locally, no account">
</p>

<p align="center"><b>English</b> · <a href="README.ko.md">한국어</a></p>

<p align="center">
  <a href="https://github.com/bung-dev/topper-releases/releases/download/latest-beta/TopperApp-beta-Setup.exe"><img src="https://img.shields.io/badge/Download%20for%20Windows-beta-2563EB?style=for-the-badge" alt="Download for Windows (beta)" height="36"></a>
  <a href="https://github.com/bung-dev/topper-releases/releases/download/latest-beta/TopperApp-beta-linux.AppImage"><img src="https://img.shields.io/badge/Download%20for%20Linux-beta-E95420?style=for-the-badge" alt="Download for Linux (beta)" height="36"></a>
  <br><sub><a href="https://github.com/bung-dev/topper-releases/releases">All releases and release notes</a></sub>
</p>

<p align="center"><a href="#quick-start">Quick start</a> · <a href="#features">Features</a> · <a href="#when-to-use-which-option">Which option to use</a> · <a href="#faq">FAQ</a> · <a href="https://github.com/bung-dev/topper-releases/issues">Report a problem</a></p>

![One transport from start to finish: route, packages, artifacts, preview, confirmation, running job, result, trace](assets/demo.gif)

Topper (Transport Hopper) is a desktop app for SAP Integration Suite that runs on Windows and, in beta, on Linux. It copies Cloud Integration (CPI) packages and artifacts from one tenant to another, for example from DEV to QA or PRD. Before anything is written it shows what the transport will create, overwrite or leave alone, and which value every externalized parameter will end up with. Then it transports, deploys if you ask it to, and keeps a record of what went where.

The screens above are from the app with sample data. The interface is in Korean; the labels this page mentions are listed under [Labels in the app](#labels-in-the-app).

## Why

| | By hand | With Topper |
|---|---|---|
| Moving | Export and import each artifact | Choose packages or single artifacts and run once |
| What will change | You find out after the import | The preview lists it before anything is written |
| Externalized parameters | Fix them for the target, iFlow by iFlow | Keep the target's values or copy the source's, per transport |
| Deploying | One artifact at a time, then check each one | One switch, and Topper waits for every result |
| What is where | Your own notes | A trace of every artifact across tenants, a history and an audit log |

## Features

- **Preview first.** See which artifacts are new, changed or unchanged, whether the target package exists, and the incoming value of every externalized parameter. Nothing is written until you confirm.
- **Keep PRD's configuration, or take DEV's.** Pick *Preserve target* or *Copy source* per transport, or set a default on a route template.
- **Transport and deploy in one run.** Topper deploys what it uploaded and waits for each deployment. When one fails, you get the tenant's own error message and can retry only the failed artifacts.
- **Safe around production.** Topper starts read-only, asks for confirmation before every real transport, and wants an extra check when the target is marked as a production tenant. Only one real transport runs at a time.
- **Know what is where.** The trace shows which version of an artifact reached which tenant, when, by whom and with which memo, and who last saved the source iFlow. The dashboard shows what is waiting to move on to the next tenant.
- **A record you can hand over.** Every preview and transport goes into the history, and every change to tenants and settings into the audit log.
- **Export a result as one file.** On a result in Jobs, History or Trace, click **Export**. Topper suggests saving it in your Downloads folder (`%USERPROFILE%\Downloads` on Windows, `~/Downloads` on Linux) as `topper-<source>-<target>-<yyyyMMdd-HHmm>.html`. Preview results can be exported too, as `topper-preview-<source>-<target>-<yyyyMMdd-HHmm>.html`. The file is a single HTML file with no outside resources or scripts, so it opens in a browser and can be passed on as it is. It holds the route, the kind (preview or real transport), the start and end times, the status, the count per grade, deploy, the parameter policy, the route template, the memo and the actor, and for each artifact its package, artifact, action, grade, deploy status, version and who saved the source iFlow, and for each failure its message and detail. Free text such as the memo or a failure message has its secrets masked, as in the logs.

Moves iFlows, script collections, message mappings and value mappings.

<table>
  <tr>
    <td width="50%"><img src="assets/dashboard.png" alt="Dashboard"><br><b>Dashboard.</b> Today's numbers, things to check and your routes.</td>
    <td width="50%"><img src="assets/confirm.png" alt="Confirmation dialog"><br><b>Confirmation.</b> The summary, the parameter policy, deploy and the production check.</td>
  </tr>
  <tr>
    <td width="50%"><img src="assets/progress.png" alt="Running job"><br><b>Progress.</b> Each artifact's stage while the job runs.</td>
    <td width="50%"><img src="assets/result.png" alt="Transport result"><br><b>Result.</b> Each artifact graded, with versions and deploy status.</td>
  </tr>
  <tr>
    <td width="50%"><img src="assets/trace.png" alt="Trace"><br><b>Trace.</b> Where each artifact arrived, with memo and actor.</td>
    <td width="50%"><img src="assets/detail.png" alt="Item detail"><br><b>Item detail.</b> Who created and last saved the source iFlow, and their comment.</td>
  </tr>
</table>

## Quick start

Topper is in beta. You need:

- **Windows** 10 or 11 (x64).
- **Linux (beta)**: x86_64, Ubuntu 22.04 or later (glibc 2.35 or later), with a key store that provides Secret Service, such as GNOME Keyring or KWallet.
- For each tenant, a service key for the Cloud Integration API (a Process Integration Runtime instance, plan `api`, client credentials). The key must be allowed to read and write integration content, and to deploy if you want Topper to deploy.

1. Download Topper for [Windows](https://github.com/bung-dev/topper-releases/releases/download/latest-beta/TopperApp-beta-Setup.exe) or [Linux](https://github.com/bung-dev/topper-releases/releases/download/latest-beta/TopperApp-beta-linux.AppImage).
   - **Windows**: run `TopperApp-beta-Setup.exe`. It does not need admin rights. Windows may show "Windows protected your PC" because the installer is not code-signed: click **More info**, then **Run anyway**.
   - **Linux**: make the `.AppImage` file executable (`chmod +x` on the file) and run it. An AppImage needs FUSE, which Ubuntu 22.04 and later have by default (`fuse3`); libfuse2 is not needed. If FUSE cannot be used on your system, run the file with `--appimage-extract-and-run`.
2. Register your source and target tenants with their service keys. Topper checks the connection and syncs the package lists.
3. Start a new transport: choose a route, packages and artifacts, and read the preview. Up to here nothing is written to the target.
4. When you are ready for a real transport, turn off read-only mode and go through the confirmation dialog.

The download button gives the newest beta. There is no stable release yet. Every version, with its release notes, is under [Releases](https://github.com/bung-dev/topper-releases/releases).

## When to use which option

When you transport an iFlow, everything inside it, such as mappings, adapters and content modifiers, is replaced by the source version. The policy only decides its externalized parameters: *Copy source* (the default) overwrites them with the source values, and *Preserve target* keeps the values already set in the target.

So moving an iFlow comes down to two choices: that policy, on the preview screen, and the *Deploy after transport* switch in the confirmation dialog.

| Situation | Parameter policy | Deploy after transport |
|---|---|---|
| You changed the content of an iFlow that already runs in PRD | Preserve target | On |
| The iFlow goes to PRD for the first time | Either. It arrives with the DEV values | Off. Set the PRD values in the tenant, then deploy there |
| You added a new externalized parameter in DEV | Preserve target. Only the new parameter arrives with its DEV value | Off. Set the new parameter in the tenant, then deploy there |
| The target should end up the same as DEV | Copy source | On, if you want it running right away |

![The preview screen. The panel on the right lists the incoming value of each externalized parameter](assets/preview.png)

- **Read the "Incoming value" column before you transport.** A row where it differs from the *Target* column is a parameter this transport will change in PRD. Under *Preserve target* that still happens for a parameter whose DEV value changed since the last transport, so a value you changed only for testing in DEV shows up here.
- **"Since the last transport" means the history on this PC.** The history is stored locally, per PC. If the same iFlow is transported from several PCs, each one compares against its own last transport. It is safer to run the transports to PRD from one PC.
- **When a deployment fails,** open the error detail of that artifact in the result, read the tenant's message, fix the cause and send only that artifact again with *Retry the failed ones*.
- **When a result says "some configuration values were left at the source value",** the iFlow was uploaded but not every PRD value was put back. It has not been deployed. Check the values in the tenant before you deploy it.

![An iFlow in the target tenant's Manage Integration Content after a transport with deploy turned on](assets/deployed.png)

An iFlow in the target tenant after a transport with *Deploy after transport* turned on. *Deployed By* starts with `sb-`, the client of the service key registered in Topper, so the deployment came from Topper and not from the tenant's web UI. Names, IDs, the version and the rest of the client ID are masked.

## Privacy and security

- **Everything stays on your PC.** There is no Topper server and no account. Topper talks to your tenants and, to check for updates, to GitHub.
- **Service keys are kept in the system's key store,** the Windows Credential Manager on Windows and Secret Service on Linux, never in a file. Tenants, history and settings are in a local SQLite database in `%LOCALAPPDATA%\Topper` on Windows and in `~/.local/share/Topper` on Linux (`$XDG_DATA_HOME/Topper` when `XDG_DATA_HOME` is set).
- **Logs are redacted.** Daily log files mask secrets, passwords, tokens and your home folder path. *Open log folder* in the settings takes you to them.
- **Updates are signed.** The release feed is signed with Ed25519 and checked against a key built into the app, and each package against the checksum in that feed. The database is backed up before every update.

## FAQ

<details>
<summary>How is this different from SAP's own transport (CTS+, Cloud Transport Management)?</summary>

Those move whole packages and are set up in BTP. Topper only needs a service key for each tenant, moves single artifacts as well as packages, and shows a preview with the value of every externalized parameter before it writes. It has no approvals or roles, so it does not replace a managed transport landscape. It is for the cases where you would otherwise export and import by hand.

</details>

<details>
<summary>Is it safe to use against production?</summary>

Topper starts in read-only mode, where it can only read and preview. A real transport needs read-only mode turned off and a confirmation every time. A tenant marked as production needs one more check in that dialog, and copying the source's configuration into it comes with a warning. Only one real transport runs at a time, and each one is written to the history and the audit log.

</details>

<details>
<summary>How do I share a result with someone else?</summary>

Export it. Open the result in Jobs, History or Trace and click **Export**. Topper suggests saving it in your Downloads folder (`%USERPROFILE%\Downloads` on Windows, `~/Downloads` on Linux) as `topper-<source>-<target>-<yyyyMMdd-HHmm>.html`. Preview results can be exported too, as `topper-preview-<source>-<target>-<yyyyMMdd-HHmm>.html`. The file is a single HTML file with no outside resources or scripts. Send it as it is, and it opens in a browser. Free text such as the memo or a failure message has its secrets masked, as in the logs.

</details>

<details>
<summary>How do updates work?</summary>

Topper checks for a new version when it starts. When one is ready, a **New version** chip appears at the top of the window.

- **Restart** installs it now.
- **Install on close** installs it the next time you close Topper.

The database is backed up before every update. Topper installs an update only if the release feed carries a valid signature and the downloaded package matches the checksum in that feed. Windows and Linux have their own update channels (`stable` and `beta` on Windows, `stable-linux` and `beta-linux` on Linux), so each system only gets its own packages.

</details>

<details>
<summary>Does it run on Linux or macOS?</summary>

Linux, yes, in beta, as an AppImage for x86_64 on Ubuntu 22.04 or later (glibc 2.35 or later). It needs a running key store that provides Secret Service, such as GNOME Keyring or KWallet. Without one Topper cannot save a service key and does not register the tenant; it never keeps keys in memory or in a file instead. There is no .deb, arm64 or macOS build. If something does not work on your desktop, please tell us in [Issues](https://github.com/bung-dev/topper-releases/issues).

</details>

<details>
<summary>Is there an English interface?</summary>

Not yet. The app is in Korean. The labels this page mentions are listed below.

</details>

<details>
<summary>How do I uninstall it?</summary>

On Windows, go to **Windows Settings → Apps → Installed apps**, find **Topper** and choose **Uninstall**. On Linux, delete the AppImage file. Your data (`%LOCALAPPDATA%\Topper` or `~/.local/share/Topper`) is left in place, so a later install picks up where you left off.

</details>

## Labels in the app

<details>
<summary>The interface is in Korean. This is how the labels on this page read in the app.</summary>

| On this page | In the app |
|---|---|
| Copy source | 원본 복사 |
| Preserve target | 대상 보존 |
| Incoming value | 들어갈 값 |
| Target | 대상 |
| Deploy after transport | 이관 뒤 배포 |
| Retry the failed ones | 실패분 다시 이관 |
| Some configuration values were left at the source value | 구성 값 일부가 원본 값으로 남음 |
| Jobs | 작업 |
| History | 이력 |
| Trace | 추적 |
| Export | 내보내기 |
| Open log folder | 로그 폴더 열기 |
| New version | 새 버전 |
| Restart | 다시 시작 |
| Install on close | 닫을 때 설치 |

</details>

## Feedback

Bug reports and feature requests are welcome in [Issues](https://github.com/bung-dev/topper-releases/issues). If Topper saves you an afternoon of exports and imports, a ⭐ helps other CPI developers find it.

This repository holds the releases. The source code is not public.

## Disclaimer

Topper is an independent project and is not affiliated with, endorsed by or sponsored by SAP SE. SAP, SAP Integration Suite and SAP Cloud Integration are trademarks of SAP SE.
