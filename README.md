<p align="center">
  <img src="assets/banner.png" alt="Topper" width="100%">
</p>

<p align="center"><b>English</b> · <a href="README.ko.md">한국어</a></p>

Topper (Transport Hopper) is a Windows desktop app that copies SAP Cloud Integration packages from one tenant to another, for example from DEV to QA or PRD. Before anything is written to the target, it shows what the transport would change.

This repository hosts the installers and the updates. Download them from [Releases](https://github.com/bung-dev/topper-releases/releases).

![Preview of a transport from DEV to PRD](assets/preview.png)

## Install

1. Open [Releases](https://github.com/bung-dev/topper-releases/releases) and download `TopperApp-stable-Setup.exe`. Beta versions are in the releases marked *Pre-release*, as `TopperApp-beta-Setup.exe`.
2. Run it. It does not need admin rights, and adds Topper to the Start menu and the desktop.
3. Register your source and target tenants with their service keys.

Windows may show "Windows protected your PC" because the installer is not code-signed. Click **More info**, then **Run anyway**.

Topper needs Windows 10 or 11 (x64) and a network connection to your SAP tenants. Checking for updates needs access to GitHub. The interface is in Korean.

## What it does

- Moves iFlows, script collections, message mappings and value mappings, and can deploy them after the upload.
- Previews a transport first: which artifacts are new, changed or unchanged, whether the target package exists, and which configuration values each iFlow would end up with.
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

## Your data

Topper runs on your PC. There is no server and no account. Service keys are kept in the Windows Credential Manager, and tenants, history and settings in `%LOCALAPPDATA%\Topper`.

## Updates

Topper checks for a new version when it starts. When one is ready, a **새 버전** (new version) chip appears at the top of the window.

- **다시 시작** (Restart) installs it now.
- **닫을 때 설치** (Install on close) installs it the next time you close Topper.

The database is backed up before every update. Topper installs an update only if the release feed carries a valid signature and the downloaded package matches the checksum in that feed.

## Uninstall

Go to **Windows Settings → Apps → Installed apps**, find **Topper** and choose **Uninstall**. The data in `%LOCALAPPDATA%\Topper` is left in place, so a later install picks up where you left off.

## Disclaimer

Topper is an independent project and is not affiliated with, endorsed by or sponsored by SAP SE. SAP, SAP Integration Suite and SAP Cloud Integration are trademarks of SAP SE.
