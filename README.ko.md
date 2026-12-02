<p align="center">
  <img src="assets/banner.png" alt="Topper" width="100%">
</p>

<p align="center"><a href="README.md">English</a> · <b>한국어</b></p>

Topper(Transport Hopper)는 SAP Cloud Integration 패키지를 한 테넌트에서 다른 테넌트로 옮기는 Windows 데스크톱 앱입니다. 예를 들어 DEV에서 QA나 PRD로 옮길 때 씁니다. 대상에 쓰기 전에 무엇이 바뀌는지 먼저 보여 줍니다.

이 저장소에는 설치 프로그램과 업데이트가 올라갑니다. [Releases](https://github.com/bung-dev/topper-releases/releases)에서 내려받으세요.

![DEV에서 PRD로 가는 이관의 미리보기](assets/preview.png)

## 설치

1. [Releases](https://github.com/bung-dev/topper-releases/releases)에서 `TopperApp-stable-Setup.exe`를 내려받습니다. 베타 버전은 *Pre-release* 표시가 있는 릴리스에 `TopperApp-beta-Setup.exe`로 있습니다.
2. 실행합니다. 관리자 권한은 필요 없고, 시작 메뉴와 바탕화면에 Topper가 생깁니다.
3. 원본과 대상 테넌트를 서비스 키로 등록합니다.

설치 프로그램에 코드 서명이 없어서 "Windows의 PC 보호" 창이 뜰 수 있습니다. **추가 정보**를 누른 뒤 **실행**을 누르면 됩니다.

Windows 10·11(x64)과 SAP 테넌트에 닿는 네트워크가 필요합니다. 업데이트를 확인하려면 GitHub에도 연결되어야 합니다.

## 하는 일

- iFlow, 스크립트 모음, 메시지 매핑, 값 매핑을 옮기고, 올린 뒤 배포까지 할 수 있습니다.
- 이관 전에 미리 봅니다. 새로 생기는 것, 바뀌는 것, 그대로인 것, 대상 패키지가 있는지, iFlow마다 구성 값이 어떻게 남는지 보여 줍니다.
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

## 데이터

Topper는 내 PC에서 동작합니다. 서버도 계정도 없습니다. 서비스 키는 Windows 자격 증명 관리자에, 테넌트·이력·설정은 `%LOCALAPPDATA%\Topper`에 둡니다.

## 업데이트

Topper는 시작할 때 새 버전을 확인합니다. 준비되면 창 위쪽에 **새 버전** 표시가 뜹니다.

- **다시 시작**을 누르면 지금 설치합니다.
- **닫을 때 설치**를 누르면 다음에 Topper를 닫을 때 설치합니다.

업데이트 전에는 데이터베이스를 백업합니다. 릴리스 피드의 서명이 유효하고, 내려받은 패키지가 그 피드의 체크섬과 맞을 때만 설치합니다.

## 제거

**Windows 설정 → 앱 → 설치된 앱**에서 **Topper**를 찾아 **제거**를 누릅니다. `%LOCALAPPDATA%\Topper`의 데이터는 그대로 남아서, 다시 설치하면 이어서 쓸 수 있습니다.

## 고지

Topper는 독립 프로젝트이며 SAP SE와 제휴하거나 SAP SE의 보증·후원을 받지 않습니다. SAP, SAP Integration Suite, SAP Cloud Integration은 SAP SE의 상표입니다.
