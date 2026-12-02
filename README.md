<p align="center">
  <img src="assets/banner.png" alt="Topper" width="100%">
</p>

<p align="center"><b>Move SAP Cloud Integration packages between tenants. Preview first, then transport.</b></p>

<p align="center">
  <a href="https://github.com/bung-dev/topper-releases/releases"><img src="https://img.shields.io/github/v/release/bung-dev/topper-releases?include_prereleases&label=release" alt="Latest release"></a>
  <img src="https://img.shields.io/badge/platform-Windows%2010%20%7C%2011-0078D4" alt="Windows 10 and 11">
</p>

<p align="center"><b>English</b> · <a href="README.ko.md">한국어</a></p>

Topper (Transport Hopper) is a Windows desktop app for SAP Integration Suite. It copies Cloud Integration (CPI) packages from one tenant to another, for example from DEV to QA or PRD, and shows what the transport will change before it writes anything.

<p align="center"><b><a href="https://github.com/bung-dev/topper-releases/releases">Download for Windows</a></b> · <a href="#quick-start">Quick start</a> · <a href="#when-to-use-which-option">Which option to use</a> · <a href="#faq">FAQ</a> · <a href="https://github.com/bung-dev/topper-releases/issues">Report a problem</a></p>

![One transport from start to finish: route, packages, artifacts, preview, confirmation, running job, result](assets/demo.gif)

One transport from start to finish. The screens are from the app, with sample data. The interface is in Korean, and the labels this page mentions are listed under [Labels in the app](#labels-in-the-app).

## Quick start

Topper is in beta. You need Windows 10 or 11 (x64) and, for each tenant, a service key for the Cloud Integration API (a Process Integration Runtime instance, plan `api`, client credentials). The key must be allowed to read and write integration content, and to deploy if you want Topper to deploy.

1. Download `TopperApp-stable-Setup.exe` from [Releases](https://github.com/bung-dev/topper-releases/releases) and run it. Beta versions are in the releases marked *Pre-release*, as `TopperApp-beta-Setup.exe`. The installer does not need admin rights.
2. Register your source and target tenants with their service keys. Topper checks the connection and syncs the package lists.
3. Start a new transport: choose a route, packages and artifacts, and read the preview. Up to here nothing is written to the target.
4. When you are ready for a real transport, turn off read-only mode and go through the confirmation dialog.

Windows may show "Windows protected your PC" because the installer is not code-signed. Click **More info**, then **Run anyway**.

## Why

Moving integration content by hand means exporting and importing each artifact, fixing its configuration for the target, deploying one by one and checking that every deployment started. Topper does this in one run, tells you how each artifact went, and keeps a record of what was moved and when.

| | By hand | With Topper |
|---|---|---|
| Moving | Export and import each artifact | Choose packages or single artifacts and run once |
| What will change | You find out after the import | The preview lists it before anything is written |
| Externalized parameters | Fix them for the target, iFlow by iFlow | Keep the target's values or copy the source's, per transport |
| Deploying | One artifact at a time, then check each one | One switch, and Topper waits for every result |
| Record | Your own notes | History and audit log |

## What it does

- **Keep PRD's externalized parameters, or overwrite them with DEV's.** When you transport an iFlow you changed in DEV, everything inside it, such as mappings, adapters and content modifiers, is replaced by the DEV version. For the externalized parameters you pick one of two policies: *Copy source* (the default) overwrites them with the DEV values, and *Preserve target* keeps the values already set in PRD. The preview lists the value each parameter will end up with. Under *Preserve target*, a parameter whose DEV value changed since the last transport still follows DEV.
- **Deploy right after the transport.** Turn on *Deploy after transport* in the confirmation dialog, and Topper deploys what it uploaded through the tenant's API and waits until each deployment has started, failed or timed out. You do not have to open the tenant and press Deploy for each artifact.
- **A failed deployment comes with the tenant's error message.** When an iFlow fails to deploy, Topper reads the error from the tenant and shows it with that artifact's result.
- Moves iFlows, script collections, message mappings and value mappings.
- Previews a transport first: which artifacts are new, changed or unchanged, whether the target package exists, and which value each externalized parameter would end up with.
- Starts in read-only mode, and asks for confirmation before every real transport.
- Shows the progress of each artifact while a job runs. A job can be cancelled.
- Grades every result as success, fix required, retryable or skipped, and can retry only the artifacts that failed.
- Records every preview and transport in a history, and every change to tenants and settings in an audit log.
- Saves the routes you use often as templates.

<table>
  <tr>
    <td width="50%"><img src="assets/confirm.png" alt="Confirmation dialog"><br>Confirmation before a real transport</td>
    <td width="50%"><img src="assets/progress.png" alt="Running job"><br>Progress of a running job</td>
  </tr>
  <tr>
    <td width="50%"><img src="assets/result.png" alt="Transport result"><br>Result of each artifact</td>
    <td width="50%"><img src="assets/history.png" alt="History"><br>History</td>
  </tr>
</table>

![An iFlow in the target tenant's Manage Integration Content after a transport with deploy turned on](assets/deployed.png)

An iFlow in the target tenant after a transport with *Deploy after transport* turned on. *Deployed By* starts with `sb-`, the client of the service key registered in Topper, so the deployment came from Topper and not from the tenant's web UI. Names, IDs, the version and the rest of the client ID are masked.

## When to use which option

Moving an iFlow comes down to two choices: the policy for externalized parameters on the preview screen (*Copy source* or *Preserve target*), and the *Deploy after transport* switch in the confirmation dialog.

| Situation | Parameter policy | Deploy after transport |
|---|---|---|
| You changed the content of an iFlow that already runs in PRD | Preserve target | On |
| The iFlow goes to PRD for the first time | Either. It arrives with the DEV values | Off. Set the PRD values in the tenant, then deploy there |
| You added a new externalized parameter in DEV | Preserve target. Only the new parameter arrives with its DEV value | Off. Set the new parameter in the tenant, then deploy there |
| The target should end up the same as DEV | Copy source | On, if you want it running right away |

![The preview screen. The panel on the right lists the incoming value of each externalized parameter](assets/preview.png)

- **Read the "Incoming value" column in the preview before you transport.** A row where it differs from the *Target* column is a parameter this transport will change in PRD. Under *Preserve target* that still happens for a parameter whose DEV value changed since the last transport, so a value you changed only for testing in DEV shows up here.
- **"Since the last transport" means the history on this PC.** The history is stored locally, per PC. If the same iFlow is transported from several PCs, each one compares against its own last transport. It is safer to run the transports to PRD from one PC.
- **When a deployment fails,** open the error detail of that artifact in the result, read the tenant's message, fix the cause and send only that artifact again with *Retry the failed ones*.
- **When a result says "some configuration values were left at the source value",** the iFlow was uploaded but not every PRD value was put back. It has not been deployed. Check the values in the tenant before you deploy it.

## Labels in the app

The interface is in Korean. This page uses English names for its labels. This is how they read in the app.

| On this page | In the app |
|---|---|
| Copy source | 원본 복사 |
| Preserve target | 대상 보존 |
| Incoming value | 들어갈 값 |
| Target | 대상 |
| Deploy after transport | 이관 뒤 배포 |
| Retry the failed ones | 실패분 다시 이관 |
| Some configuration values were left at the source value | 구성 값 일부가 원본 값으로 남음 |
| New version | 새 버전 |
| Restart | 다시 시작 |
| Install on close | 닫을 때 설치 |

## FAQ

<details>
<summary>How is this different from SAP's own transport (CTS+, Cloud Transport Management)?</summary>

Those move whole packages and are set up in BTP. Topper only needs a service key for each tenant, moves single artifacts as well as packages, and shows a preview with the value of every externalized parameter before it writes. It has no approvals or roles, so it does not replace a managed transport landscape. It is for the cases where you would otherwise export and import by hand.

</details>

<details>
<summary>Is it safe to use against production?</summary>

Topper starts in read-only mode, where it can only read and preview. A real transport needs read-only mode turned off and a confirmation every time, only one runs at a time, and each one is written to the history and the audit log.

</details>

<details>
<summary>Does anything leave my PC?</summary>

Topper connects to your tenants and, to check for updates, to GitHub. There is no Topper server and no account. Service keys are kept in the Windows Credential Manager, and tenants, history and settings in `%LOCALAPPDATA%\Topper`.

</details>

<details>
<summary>How do updates work?</summary>

Topper checks for a new version when it starts. When one is ready, a **New version** chip appears at the top of the window.

- **Restart** installs it now.
- **Install on close** installs it the next time you close Topper.

The database is backed up before every update. Topper installs an update only if the release feed carries a valid signature and the downloaded package matches the checksum in that feed.

</details>

<details>
<summary>How do I uninstall it?</summary>

Go to **Windows Settings → Apps → Installed apps**, find **Topper** and choose **Uninstall**. The data in `%LOCALAPPDATA%\Topper` is left in place, so a later install picks up where you left off.

</details>

<details>
<summary>Is there an English interface?</summary>

Not yet. The app is in Korean.

</details>

## Feedback

Bug reports and feature requests are welcome in [Issues](https://github.com/bung-dev/topper-releases/issues). If Topper saves you time, a star helps other CPI developers find it.

## Disclaimer

Topper is an independent project and is not affiliated with, endorsed by or sponsored by SAP SE. SAP, SAP Integration Suite and SAP Cloud Integration are trademarks of SAP SE.
