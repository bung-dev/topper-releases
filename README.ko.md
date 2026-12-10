<p align="center">
  <img src="assets/banner.png" alt="Topper" width="100%">
</p>

<h3 align="center">SAP Cloud Integration 콘텐츠를 테넌트 사이로 옮깁니다.<br>쓰기 전에 무엇이 바뀌는지 먼저 보여 줍니다.</h3>

<p align="center">
  <a href="https://github.com/bung-dev/topper-releases/releases"><img src="https://img.shields.io/github/v/release/bung-dev/topper-releases?include_prereleases&sort=semver&filter=v*&label=release" alt="최신 릴리스"></a>
  <img src="https://img.shields.io/badge/Windows-10%20%7C%2011-0078D4" alt="Windows 10·11">
  <img src="https://img.shields.io/badge/Linux-beta-E95420" alt="Linux(베타)">
  <img src="https://img.shields.io/badge/runs-locally%2C%20no%20account-22C55E" alt="내 PC에서 동작, 계정 없음">
</p>

<p align="center"><a href="README.md">English</a> · <b>한국어</b></p>

<p align="center">
  <a href="https://github.com/bung-dev/topper-releases/releases/download/latest-beta/TopperApp-beta-Setup.exe"><img src="https://img.shields.io/badge/Download%20for%20Windows-beta-2563EB?style=for-the-badge" alt="Windows용 내려받기(베타)" height="36"></a>
  <a href="https://github.com/bung-dev/topper-releases/releases/download/latest-beta/TopperApp-beta-linux.AppImage"><img src="https://img.shields.io/badge/Download%20for%20Linux-beta-E95420?style=for-the-badge" alt="Linux용 내려받기(베타)" height="36"></a>
  <br><sub><a href="https://github.com/bung-dev/topper-releases/releases">모든 릴리스와 릴리스 노트</a></sub>
</p>

<p align="center"><a href="#빠른-시작">빠른 시작</a> · <a href="#하는-일">하는 일</a> · <a href="#상황별-사용법">상황별 사용법</a> · <a href="#자주-묻는-질문">자주 묻는 질문</a> · <a href="https://github.com/bung-dev/topper-releases/issues">문제 알리기</a></p>

![이관 한 번의 처음부터 끝까지: 경로, 패키지, 아티팩트, 미리보기, 확인 창, 실행 중인 작업, 결과, 추적](assets/demo.gif)

Topper(Transport Hopper)는 SAP Integration Suite용 데스크톱 앱입니다. Windows에서 쓰고, Linux에서는 베타로 쓸 수 있습니다. Cloud Integration(CPI) 패키지와 아티팩트를 한 테넌트에서 다른 테넌트로, 예를 들어 DEV에서 QA나 PRD로 옮깁니다. 쓰기 전에 무엇이 새로 생기고, 덮이고, 그대로인지, 외부화 파라미터마다 어떤 값이 들어갈지 보여 줍니다. 그다음 이관하고, 원하면 배포까지 하고, 무엇이 어디로 갔는지 기록으로 남깁니다.

위 화면은 실제 앱이고 데이터는 예시입니다.

## 왜 쓰나요

| | 손으로 | Topper로 |
|---|---|---|
| 옮기기 | 아티팩트마다 내보내고 가져오기 | 패키지나 아티팩트를 골라 한 번에 실행 |
| 무엇이 바뀌는지 | 가져온 뒤에야 알게 됨 | 쓰기 전에 미리보기에서 확인 |
| 외부화 파라미터 | iFlow마다 대상에 맞게 고치기 | 이관할 때 대상 값을 둘지 원본 값을 복사할지 선택 |
| 배포 | 하나씩 배포하고 하나씩 확인 | 스위치 하나, 결과는 Topper가 끝까지 확인 |
| 무엇이 어디에 있는지 | 직접 적어 둔 메모 | 테넌트별 아티팩트 추적, 이력, 감사 기록 |

## 하는 일

- **먼저 미리 봅니다.** 새로 생기는 것, 바뀌는 것, 그대로인 것, 대상 패키지가 있는지, 외부화 파라미터마다 들어갈 값을 보여 줍니다. 확인하기 전에는 아무것도 쓰지 않습니다.
- **PRD 구성 값을 지킬지, DEV 값을 가져갈지 고릅니다.** 이관마다 *대상 보존*이나 *원본 복사*를 고르고, 경로 템플릿에 기본값을 정해 둘 수 있습니다.
- **이관과 배포를 한 번에 합니다.** 올린 아티팩트를 배포하고 배포마다 결과를 기다립니다. 실패하면 테넌트가 보낸 오류 메시지를 보여 주고, 실패한 것만 다시 이관할 수 있습니다.
- **운영 테넌트 앞에서 조심합니다.** 읽기 전용으로 시작하고, 실제 이관은 매번 확인 창을 거치며, 운영으로 표시한 테넌트로 갈 때는 한 번 더 확인합니다. 실제 이관은 한 번에 하나만 돕니다.
- **무엇이 어디에 있는지 압니다.** 추적 화면은 아티팩트의 어느 버전이 언제, 누구에 의해, 어떤 메모와 함께 어느 테넌트에 들어갔는지, 원본 iFlow를 마지막으로 저장한 사람이 누구인지 보여 줍니다. 대시보드는 다음 테넌트로 넘어가길 기다리는 것을 보여 줍니다.
- **넘겨줄 수 있는 기록을 남깁니다.** 모든 미리보기와 이관은 이력에, 테넌트와 설정 변경은 감사 기록에 남습니다.
- **결과를 파일 하나로 내보냅니다.** 작업·이력·추적의 결과 화면에서 **내보내기**를 누르면 다운로드 폴더(Windows는 `%USERPROFILE%\Downloads`, Linux는 `~/Downloads`)에 `topper-<원본>-<대상>-<yyyyMMdd-HHmm>.html`로 저장하도록 제안합니다. 미리보기 결과도 `topper-preview-<원본>-<대상>-<yyyyMMdd-HHmm>.html`로 내보낼 수 있습니다. 파일은 외부 리소스나 스크립트가 없는 HTML 하나라서 브라우저로 열고 그대로 넘겨줄 수 있습니다. 경로, 종류(미리보기/실제 이관), 시작·끝 시각, 상태, 등급별 개수, 배포, 구성 값 정책, 경로 템플릿, 메모, 실행자가 담기고, 아티팩트마다 패키지, 아티팩트, 동작, 등급, 배포 상태, 버전, 원본 iFlow를 저장한 사람이, 실패한 것은 실패 메시지와 오류 상세가 담깁니다. 메모나 실패 메시지 같은 자유 글은 로그처럼 비밀값을 가립니다.

iFlow, 스크립트 모음, 메시지 매핑, 값 매핑을 옮깁니다.

<table>
  <tr>
    <td width="50%"><img src="assets/dashboard.png" alt="대시보드"><br><b>대시보드.</b> 오늘의 숫자, 확인할 것, 자주 쓰는 경로.</td>
    <td width="50%"><img src="assets/confirm.png" alt="확인 창"><br><b>확인 창.</b> 요약, 구성 값 정책, 배포, 운영 확인.</td>
  </tr>
  <tr>
    <td width="50%"><img src="assets/progress.png" alt="실행 중인 작업"><br><b>진행.</b> 작업이 도는 동안 아티팩트별 단계.</td>
    <td width="50%"><img src="assets/result.png" alt="이관 결과"><br><b>결과.</b> 아티팩트별 등급, 버전, 배포 상태.</td>
  </tr>
  <tr>
    <td width="50%"><img src="assets/trace.png" alt="추적"><br><b>추적.</b> 아티팩트가 들어간 곳, 메모와 실행자.</td>
    <td width="50%"><img src="assets/detail.png" alt="항목 상세"><br><b>항목 상세.</b> 원본 iFlow를 만든 사람, 마지막으로 저장한 사람과 그 코멘트.</td>
  </tr>
</table>

## 빠른 시작

Topper는 베타입니다. 다음이 필요합니다.

- **Windows** 10·11(x64).
- **Linux(베타)**: x86_64, Ubuntu 22.04 이상(glibc 2.35 이상), Secret Service를 제공하는 키 저장소(GNOME Keyring, KWallet 등).
- 테넌트마다 Cloud Integration API용 서비스 키(Process Integration Runtime 인스턴스, `api` 플랜, 클라이언트 자격 증명). 키에는 통합 콘텐츠를 읽고 쓰는 권한이 있어야 하고, Topper로 배포까지 하려면 배포 권한도 있어야 합니다.

1. [Windows용](https://github.com/bung-dev/topper-releases/releases/download/latest-beta/TopperApp-beta-Setup.exe)이나 [Linux용](https://github.com/bung-dev/topper-releases/releases/download/latest-beta/TopperApp-beta-linux.AppImage) 파일을 내려받습니다.
   - **Windows**: `TopperApp-beta-Setup.exe`를 실행합니다. 관리자 권한은 필요 없습니다. 설치 파일에 코드 서명이 없어서 "Windows의 PC 보호" 창이 뜰 수 있습니다. **추가 정보**를 누른 뒤 **실행**을 누르면 됩니다.
   - **Linux**: `.AppImage` 파일에 실행 권한을 주고(파일에 `chmod +x`) 실행합니다. AppImage는 FUSE가 필요한데, Ubuntu 22.04 이상에는 기본으로 있습니다(`fuse3`). libfuse2는 필요 없습니다. FUSE를 쓸 수 없는 환경이면 `--appimage-extract-and-run`을 붙여 실행합니다.
2. 원본과 대상 테넌트를 서비스 키로 등록합니다. Topper가 연결을 확인하고 패키지 목록을 동기화합니다.
3. 새 이관을 시작해 경로, 패키지, 아티팩트를 고르고 미리보기를 봅니다. 여기까지는 대상에 아무것도 쓰지 않습니다.
4. 실제로 옮길 준비가 되면 읽기 전용을 끄고 확인 창을 거쳐 이관합니다.

내려받기 버튼은 가장 최근 베타를 줍니다. stable 릴리스는 아직 없습니다. 모든 버전과 릴리스 노트는 [Releases](https://github.com/bung-dev/topper-releases/releases)에 있습니다.

## 상황별 사용법

iFlow를 이관하면 매핑, 어댑터, Content Modifier 같은 iFlow 안의 내용은 원본 것으로 바뀝니다. 정책이 정하는 것은 외부화 파라미터(Externalized Parameters, 앱에서는 "구성 값")뿐입니다. *원본 복사*(기본값)는 원본 값으로 덮어쓰고, *대상 보존*은 대상에 설정된 값을 남깁니다.

그래서 iFlow를 옮길 때 고르는 것은 두 가지입니다. 미리보기 화면의 이 정책과 확인 창의 *이관 뒤 배포* 스위치입니다.

| 상황 | 구성 값 정책 | 이관 뒤 배포 |
|---|---|---|
| PRD에서 이미 돌고 있는 iFlow의 내용을 고쳤다 | 대상 보존 | 켬 |
| PRD에 처음 올리는 iFlow다 | 어느 쪽이든 DEV 값으로 들어감 | 끔. 테넌트에서 PRD 값을 넣은 뒤 거기서 배포 |
| DEV에서 외부화 파라미터를 새로 추가했다 | 대상 보존. 새 파라미터만 DEV 값으로 들어감 | 끔. 테넌트에서 새 파라미터 값을 넣은 뒤 거기서 배포 |
| 대상을 DEV와 똑같이 맞추려 한다 | 원본 복사 | 바로 돌려야 하면 켬 |

![미리보기 화면. 오른쪽 패널에 외부화 파라미터마다 들어갈 값이 나옵니다](assets/preview.png)

- **이관 전에 미리보기의 "들어갈 값"을 봅니다.** *대상*과 *들어갈 값*이 다른 줄이 이번 이관으로 PRD에서 바뀌는 파라미터입니다. *대상 보존*이어도 지난 이관 뒤로 DEV에서 값을 바꾼 파라미터는 DEV 값이 들어가므로, DEV에서 테스트하려고 바꿔 둔 값이 있으면 여기에 나타납니다.
- **"지난 이관"은 이 PC의 이력이 기준입니다.** 이력은 PC마다 따로 저장됩니다. 같은 iFlow를 여러 PC에서 옮기면 PC마다 자기 이력의 지난 이관과 비교합니다. PRD로 가는 이관은 한 PC에서 하는 편이 안전합니다.
- **배포가 실패하면** 결과에서 그 아티팩트의 오류 상세를 열어 테넌트의 메시지를 확인하고, 원인을 고친 뒤 *실패분 다시 이관*으로 그 아티팩트만 다시 보냅니다.
- **결과에 "구성 값 일부가 원본 값으로 남음"이 나오면** iFlow는 올라갔지만 PRD 값을 다 되돌리지 못한 것입니다. 배포는 되지 않았습니다. 테넌트에서 값을 확인한 뒤 배포합니다.

![이관 뒤 배포를 켜고 이관한 뒤, 대상 테넌트의 Manage Integration Content에 보이는 iFlow](assets/deployed.png)

*이관 뒤 배포*를 켜고 이관한 뒤 대상 테넌트에서 본 iFlow입니다. *Deployed By*가 `sb-`로 시작하는, Topper에 등록한 서비스 키의 클라이언트로 나오므로, 테넌트 화면에서 누른 것이 아니라 Topper가 배포한 것입니다. 이름, ID, 버전과 클라이언트 ID의 나머지는 가렸습니다.

## 개인정보와 보안

- **모든 것이 내 PC에 남습니다.** Topper 서버도 계정도 없습니다. Topper는 등록한 테넌트에, 업데이트를 확인할 때 GitHub에 연결합니다.
- **서비스 키는 시스템의 키 저장소에 둡니다.** Windows는 Windows 자격 증명 관리자, Linux는 Secret Service이고, 파일에 쓰지 않습니다. 테넌트·이력·설정은 로컬 SQLite 데이터베이스에 있습니다. Windows에서는 `%LOCALAPPDATA%\Topper`, Linux에서는 `~/.local/share/Topper`(`XDG_DATA_HOME`을 설정했으면 `$XDG_DATA_HOME/Topper`)입니다.
- **로그는 가려서 씁니다.** 날짜별 로그 파일에서 비밀값, 비밀번호, 토큰, 내 홈 폴더 경로를 가립니다. 설정의 *로그 폴더 열기*로 열 수 있습니다.
- **업데이트는 서명되어 있습니다.** 릴리스 피드는 Ed25519로 서명되어 있고 앱에 내장된 키로 검증하며, 패키지는 그 피드의 체크섬과 대조합니다. 업데이트 전에는 데이터베이스를 백업합니다.

## 자주 묻는 질문

<details>
<summary>SAP의 전송 기능(CTS+, Cloud Transport Management)과는 무엇이 다른가요?</summary>

그쪽은 패키지를 통째로 옮기고 BTP에서 설정해야 합니다. Topper는 테넌트마다 서비스 키만 있으면 되고, 패키지뿐 아니라 아티팩트 하나만도 옮기며, 쓰기 전에 외부화 파라미터마다 들어갈 값까지 미리 보여 줍니다. 승인이나 역할 기능은 없어서 관리되는 전송 체계를 대신하지는 않습니다. 손으로 내보내고 가져오던 일을 대신하는 도구입니다.

</details>

<details>
<summary>운영 테넌트에 써도 안전한가요?</summary>

Topper는 읽기 전용으로 시작하고, 이때는 읽기와 미리보기만 할 수 있습니다. 실제 이관은 읽기 전용을 끄고 매번 확인 창을 거쳐야 합니다. 운영으로 표시한 테넌트로 갈 때는 그 창에서 운영 확인을 한 번 더 체크해야 하고, 원본 구성 값을 그대로 덮을 때는 경고가 나옵니다. 실제 이관은 한 번에 하나만 실행되고, 모두 이력과 감사 기록에 남습니다.

</details>

<details>
<summary>결과를 다른 사람에게 넘기려면?</summary>

내보내면 됩니다. 작업·이력·추적에서 결과를 열고 **내보내기**를 누릅니다. 다운로드 폴더(Windows는 `%USERPROFILE%\Downloads`, Linux는 `~/Downloads`)에 `topper-<원본>-<대상>-<yyyyMMdd-HHmm>.html`로 저장하도록 제안합니다. 미리보기 결과도 `topper-preview-<원본>-<대상>-<yyyyMMdd-HHmm>.html`로 내보낼 수 있습니다. 파일은 외부 리소스나 스크립트가 없는 HTML 하나입니다. 그대로 보내면 브라우저로 열 수 있습니다. 메모나 실패 메시지 같은 자유 글은 로그처럼 비밀값을 가립니다.

</details>

<details>
<summary>업데이트는 어떻게 되나요?</summary>

Topper는 시작할 때 새 버전을 확인합니다. 준비되면 창 위쪽에 **새 버전** 표시가 뜹니다.

- **다시 시작**을 누르면 지금 설치합니다.
- **닫을 때 설치**를 누르면 다음에 Topper를 닫을 때 설치합니다.

업데이트 전에는 데이터베이스를 백업합니다. 릴리스 피드의 서명이 유효하고, 내려받은 패키지가 그 피드의 체크섬과 맞을 때만 설치합니다. Windows와 Linux는 업데이트 채널이 따로 있어서(Windows는 `stable`·`beta`, Linux는 `stable-linux`·`beta-linux`) 각 시스템은 자기 패키지만 받습니다.

</details>

<details>
<summary>Linux나 macOS에서 쓸 수 있나요?</summary>

Linux는 베타로 쓸 수 있습니다. x86_64, Ubuntu 22.04 이상(glibc 2.35 이상)용 AppImage입니다. Secret Service를 제공하는 키 저장소(GNOME Keyring, KWallet 등)가 실행 중이어야 합니다. 없으면 서비스 키를 저장하지 못해 테넌트를 등록하지 않으며, 키를 메모리나 파일에 대신 보관하지 않습니다. .deb, arm64, macOS용 빌드는 없습니다. 쓰는 데스크톱에서 잘 안 되는 것이 있으면 [Issues](https://github.com/bung-dev/topper-releases/issues)에 알려 주세요.

</details>

<details>
<summary>영어 화면이 있나요?</summary>

아직 없습니다. 화면은 한국어입니다.

</details>

<details>
<summary>어떻게 제거하나요?</summary>

Windows는 **Windows 설정 → 앱 → 설치된 앱**에서 **Topper**를 찾아 **제거**를 누릅니다. Linux는 AppImage 파일을 지웁니다. 데이터(`%LOCALAPPDATA%\Topper` 또는 `~/.local/share/Topper`)는 그대로 남아서, 다시 설치하면 이어서 쓸 수 있습니다.

</details>

## 의견

버그와 기능 제안은 [Issues](https://github.com/bung-dev/topper-releases/issues)에 남겨 주세요. Topper가 내보내고 가져오던 오후를 줄여 줬다면 ⭐를 눌러 주세요. 다른 CPI 개발자가 찾는 데 도움이 됩니다.

이 저장소에는 릴리스만 있습니다. 소스 코드는 공개하지 않습니다.

## 고지

Topper는 독립 프로젝트이며 SAP SE와 제휴하거나 SAP SE의 보증·후원을 받지 않습니다. SAP, SAP Integration Suite, SAP Cloud Integration은 SAP SE의 상표입니다.
