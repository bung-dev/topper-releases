<p align="center">
  <img src="assets/banner.png" alt="Topper" width="100%">
</p>

<p align="center"><b>SAP Cloud Integration 패키지를 테넌트 사이에 옮깁니다. 먼저 미리 보고, 그다음 이관합니다.</b></p>

<p align="center">
  <a href="https://github.com/bung-dev/topper-releases/releases"><img src="https://img.shields.io/github/v/release/bung-dev/topper-releases?include_prereleases&label=release" alt="최신 릴리스"></a>
  <img src="https://img.shields.io/badge/platform-Windows%2010%20%7C%2011-0078D4" alt="Windows 10·11">
</p>

<p align="center"><a href="README.md">English</a> · <b>한국어</b></p>

Topper(Transport Hopper)는 SAP Integration Suite용 Windows 데스크톱 앱입니다. Cloud Integration(CPI) 패키지를 한 테넌트에서 다른 테넌트로, 예를 들어 DEV에서 QA나 PRD로 옮기고, 대상에 쓰기 전에 무엇이 바뀌는지 먼저 보여 줍니다.

<p align="center"><b><a href="https://github.com/bung-dev/topper-releases/releases">Windows용 내려받기</a></b> · <a href="#빠른-시작">빠른 시작</a> · <a href="#상황별-사용법">상황별 사용법</a> · <a href="#자주-묻는-질문">자주 묻는 질문</a> · <a href="https://github.com/bung-dev/topper-releases/issues">문제 알리기</a></p>

![이관 한 번의 처음부터 끝까지: 경로, 패키지, 아티팩트, 미리보기, 확인 창, 실행 중인 작업, 결과](assets/demo.gif)

이관 한 번의 처음부터 끝까지입니다. 화면은 실제 앱이고 데이터는 예시입니다.

## 빠른 시작

Topper는 베타입니다. Windows 10·11(x64)과, 테넌트마다 Cloud Integration API용 서비스 키(Process Integration Runtime 인스턴스, `api` 플랜, 클라이언트 자격 증명)가 필요합니다. 키에는 통합 콘텐츠를 읽고 쓰는 권한이 있어야 하고, Topper로 배포까지 하려면 배포 권한도 있어야 합니다.

1. [Releases](https://github.com/bung-dev/topper-releases/releases)에서 `TopperApp-stable-Setup.exe`를 내려받아 실행합니다. 베타 버전은 *Pre-release* 표시가 있는 릴리스에 `TopperApp-beta-Setup.exe`로 있습니다. 관리자 권한은 필요 없습니다.
2. 원본과 대상 테넌트를 서비스 키로 등록합니다. Topper가 연결을 확인하고 패키지 목록을 동기화합니다.
3. 새 이관을 시작해 경로, 패키지, 아티팩트를 고르고 미리보기를 봅니다. 여기까지는 대상에 아무것도 쓰지 않습니다.
4. 실제로 옮길 준비가 되면 읽기 전용을 끄고 확인 창을 거쳐 이관합니다.

설치 프로그램에 코드 서명이 없어서 "Windows의 PC 보호" 창이 뜰 수 있습니다. **추가 정보**를 누른 뒤 **실행**을 누르면 됩니다.

## 왜 쓰나요

통합 콘텐츠를 손으로 옮기면 아티팩트마다 내보내고 가져오고, 대상에 맞게 구성 값을 고치고, 하나씩 배포한 뒤 배포가 됐는지 확인해야 합니다. Topper는 이 과정을 한 번에 실행하고, 아티팩트마다 결과를 알려 주고, 무엇을 언제 옮겼는지 기록으로 남깁니다.

| | 손으로 | Topper로 |
|---|---|---|
| 옮기기 | 아티팩트마다 내보내고 가져오기 | 패키지나 아티팩트를 골라 한 번에 실행 |
| 무엇이 바뀌는지 | 가져온 뒤에야 알게 됨 | 쓰기 전에 미리보기에서 확인 |
| 외부화 파라미터 | iFlow마다 대상에 맞게 고치기 | 이관할 때 대상 값을 둘지 원본 값을 복사할지 선택 |
| 배포 | 하나씩 배포하고 하나씩 확인 | 스위치 하나, 결과는 Topper가 끝까지 확인 |
| 기록 | 직접 적어 둔 메모 | 이력과 감사 기록 |

## 하는 일

- **외부화 파라미터를 PRD 값 그대로 둘지, DEV 값으로 덮어쓸지 고릅니다.** DEV에서 고친 iFlow를 이관하면 매핑, 어댑터, Content Modifier 같은 iFlow 안의 내용은 DEV 것으로 바뀝니다. 외부화 파라미터(Externalized Parameters, 앱에서는 "구성 값")는 둘 중 하나를 고릅니다. *원본 복사*(기본값)는 DEV 값으로 덮어쓰고, *대상 보존*은 PRD에 설정된 값을 남깁니다. 파라미터마다 어떤 값이 들어갈지는 미리보기에서 확인합니다. *대상 보존*에서도 지난 이관 뒤로 DEV에서 값을 바꾼 파라미터는 DEV 값을 따릅니다.
- **이관하고 바로 배포합니다.** 확인 창에서 *이관 뒤 배포*를 켜면 올린 아티팩트를 테넌트 API로 배포하고, 배포가 시작됐는지, 실패했는지, 시간이 초과됐는지까지 확인합니다. 테넌트에 들어가 아티팩트마다 Deploy를 누를 필요가 없습니다.
- **배포가 실패하면 테넌트의 오류 메시지를 보여 줍니다.** iFlow 배포가 실패하면 테넌트에서 오류 내용을 읽어 와 그 아티팩트의 결과와 함께 보여 줍니다.
- iFlow, 스크립트 모음, 메시지 매핑, 값 매핑을 옮깁니다.
- 이관 전에 미리 봅니다. 새로 생기는 것, 바뀌는 것, 그대로인 것, 대상 패키지가 있는지, 외부화 파라미터마다 어떤 값이 들어가는지 보여 줍니다.
- 읽기 전용으로 시작하고, 실제 이관은 매번 확인 창을 거칩니다.
- 작업이 도는 동안 아티팩트별 진행 상황을 보여 줍니다. 작업은 취소할 수 있습니다.
- 결과마다 성공, 수정 필요, 다시 시도 가능, 건너뜀 등급을 매기고, 실패한 것만 다시 이관할 수 있습니다.
- 모든 미리보기와 이관은 이력에, 테넌트와 설정 변경은 감사 기록에 남습니다.
- 자주 쓰는 경로를 템플릿으로 저장합니다.

<table>
  <tr>
    <td width="50%"><img src="assets/confirm.png" alt="확인 창"><br>실제 이관 전 확인 창</td>
    <td width="50%"><img src="assets/progress.png" alt="실행 중인 작업"><br>실행 중인 작업의 진행 상황</td>
  </tr>
  <tr>
    <td width="50%"><img src="assets/result.png" alt="이관 결과"><br>아티팩트별 결과</td>
    <td width="50%"><img src="assets/history.png" alt="이력"><br>이력</td>
  </tr>
</table>

![이관 뒤 배포를 켜고 이관한 뒤, 대상 테넌트의 Manage Integration Content에 보이는 iFlow](assets/deployed.png)

*이관 뒤 배포*를 켜고 이관한 뒤 대상 테넌트에서 본 iFlow입니다. *Deployed By*가 `sb-`로 시작하는, Topper에 등록한 서비스 키의 클라이언트로 나오므로, 테넌트 화면에서 누른 것이 아니라 Topper가 배포한 것입니다. 이름, ID, 버전과 클라이언트 ID의 나머지는 가렸습니다.

## 상황별 사용법

iFlow를 옮길 때 고르는 것은 두 가지입니다. 미리보기 화면의 구성 값 정책(*원본 복사* 또는 *대상 보존*)과 확인 창의 *이관 뒤 배포* 스위치입니다.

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

## 자주 묻는 질문

<details>
<summary>SAP의 전송 기능(CTS+, Cloud Transport Management)과는 무엇이 다른가요?</summary>

그쪽은 패키지를 통째로 옮기고 BTP에서 설정해야 합니다. Topper는 테넌트마다 서비스 키만 있으면 되고, 패키지뿐 아니라 아티팩트 하나만도 옮기며, 쓰기 전에 외부화 파라미터마다 들어갈 값까지 미리 보여 줍니다. 승인이나 역할 기능은 없어서 관리되는 전송 체계를 대신하지는 않습니다. 손으로 내보내고 가져오던 일을 대신하는 도구입니다.

</details>

<details>
<summary>운영 테넌트에 써도 안전한가요?</summary>

Topper는 읽기 전용으로 시작하고, 이때는 읽기와 미리보기만 할 수 있습니다. 실제 이관은 읽기 전용을 끄고 매번 확인 창을 거쳐야 하며, 한 번에 하나만 실행되고, 모두 이력과 감사 기록에 남습니다.

</details>

<details>
<summary>내 PC 밖으로 나가는 것이 있나요?</summary>

Topper는 등록한 테넌트에 연결하고, 업데이트를 확인할 때 GitHub에 연결합니다. Topper 서버도 계정도 없습니다. 서비스 키는 Windows 자격 증명 관리자에, 테넌트·이력·설정은 `%LOCALAPPDATA%\Topper`에 둡니다.

</details>

<details>
<summary>업데이트는 어떻게 되나요?</summary>

Topper는 시작할 때 새 버전을 확인합니다. 준비되면 창 위쪽에 **새 버전** 표시가 뜹니다.

- **다시 시작**을 누르면 지금 설치합니다.
- **닫을 때 설치**를 누르면 다음에 Topper를 닫을 때 설치합니다.

업데이트 전에는 데이터베이스를 백업합니다. 릴리스 피드의 서명이 유효하고, 내려받은 패키지가 그 피드의 체크섬과 맞을 때만 설치합니다.

</details>

<details>
<summary>어떻게 제거하나요?</summary>

**Windows 설정 → 앱 → 설치된 앱**에서 **Topper**를 찾아 **제거**를 누릅니다. `%LOCALAPPDATA%\Topper`의 데이터는 그대로 남아서, 다시 설치하면 이어서 쓸 수 있습니다.

</details>

<details>
<summary>영어 화면이 있나요?</summary>

아직 없습니다. 화면은 한국어입니다.

</details>

## 의견

버그와 기능 제안은 [Issues](https://github.com/bung-dev/topper-releases/issues)에 남겨 주세요. Topper가 도움이 됐다면 스타를 눌러 주세요. 다른 CPI 개발자가 찾는 데 도움이 됩니다.

## 고지

Topper는 독립 프로젝트이며 SAP SE와 제휴하거나 SAP SE의 보증·후원을 받지 않습니다. SAP, SAP Integration Suite, SAP Cloud Integration은 SAP SE의 상표입니다.
