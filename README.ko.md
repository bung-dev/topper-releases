<div align="center">

<img src="https://img.shields.io/badge/Topper-releases-1D4ED8?style=for-the-badge" alt="Topper releases">

# Topper Releases

**Topper 설치 파일과 업데이트 목록 — SAP Cloud Integration 패키지를 테넌트 사이에 옮기는 Windows 데스크톱 앱입니다.**

[![Latest release](https://img.shields.io/github/v/release/bung-dev/topper-releases?include_prereleases&style=flat-square&label=latest)](https://github.com/bung-dev/topper-releases/releases)
[![Platform](https://img.shields.io/badge/platform-Windows%2010%20%7C%2011%20x64-0078D4?style=flat-square&logo=windows)](#요구-사항)
[![Signed feed](https://img.shields.io/badge/update%20feed-Ed25519%20signed-16A34A?style=flat-square)](#업데이트-방식)

[English](README.md) · **한국어**

</div>

---

이 저장소에는 **릴리스 파일만** 있습니다. 릴리스는 Topper 소스에서 자동으로 빌드·패키징·서명되어 올라오며, 여기서 손으로 고치는 것은 없습니다.

## 내려받기

**[Releases](https://github.com/bung-dev/topper-releases/releases)**에서 버전을 고르세요.

| 채널 | 태그 | 설치 파일 | 용도 |
|---|---|---|---|
| **Stable** | `v<x.y.z>` | `TopperApp-stable-Setup.exe` | 일반 사용 |
| **Beta** | `v<x.y.z>-beta.<n>` (pre-release) | `TopperApp-beta-Setup.exe` | 새 버전 미리 써 보기 |

한 채널에서 설치한 앱은 그 채널의 업데이트만 받습니다.

## 설치

1. 원하는 채널의 `Setup.exe`를 내려받아 실행합니다.
2. Topper는 **지금 Windows 사용자에게만** 설치되고, 관리자 권한이 필요 없습니다. 시작 메뉴와 바탕화면에 **Topper**가 생깁니다.

> 설치 파일에 아직 코드 서명이 없어 **Windows SmartScreen** 경고가 뜰 수 있습니다.
> **추가 정보 → 실행**을 누르면 계속 설치됩니다.

| 무엇 | 위치 |
|---|---|
| 앱 | `%LOCALAPPDATA%\TopperApp` |
| 데이터(테넌트, 이력, 설정) | `%LOCALAPPDATA%\Topper` |
| 업데이트 전 백업 | `%LOCALAPPDATA%\Topper\backups` (최근 3개 유지) |
| 테넌트 서비스 키 | Windows 자격 증명 관리자 |

## 업데이트 방식

```mermaid
sequenceDiagram
    participant App as Topper (설치된 앱)
    participant Repo as topper-releases
    App->>Repo: releases.<채널>.json + .sig
    App->>App: 앱에 든 공개키로<br>Ed25519 서명 확인
    alt 서명이 맞음
        App->>Repo: 새 패키지 내려받기
        App->>App: 서명된 목록의 SHA-256과<br>패키지 대조
        App-->>App: "새 버전 x.y.z" 표시
    else 서명이 없거나 틀림
        App-->>App: 그 릴리스를 무시, 설치 안 함
    end
```

- Topper는 시작한 뒤 한 번, 또는 설정 화면에서 **업데이트 확인**을 누를 때 새 버전을 찾습니다.
- 모든 릴리스의 버전 목록은 **Ed25519로 서명**됩니다. 앱은 서명이 앱에 든 공개키와 맞는 목록만 믿고, 패키지는 그 목록의 SHA-256과 같아야 합니다.
- 새 버전이 준비되면 상단 바에 칩이 뜹니다. **다시 시작**을 누르면 바로 설치하고, **닫을 때 설치**를 누르면 다음에 Topper를 닫을 때 설치합니다.
- 설치하기 전에 Topper는 **데이터베이스를 백업**합니다. 백업이 실패하면 설치하지 않습니다.

## 릴리스에 들어 있는 파일

| 파일 | 용도 |
|---|---|
| `TopperApp-<채널>-Setup.exe` | 설치 파일 |
| `TopperApp-<채널>-Portable.zip` | 설치 없이 쓰는 휴대용 |
| `TopperApp-<버전>-<채널>-full.nupkg` | 전체 업데이트 패키지 |
| `releases.<채널>.json` | 앱이 읽는 버전 목록 |
| `releases.<채널>.json.sig` | 버전 목록의 Ed25519 서명 |
| `RELEASES-<채널>`, `assets.<채널>.json` | 패키징 정보 |

## 제거

**설정 → 앱 → 설치된 앱**에서 **Topper**를 제거합니다.
앱 폴더는 지워지지만 `%LOCALAPPDATA%\Topper`의 데이터는 남아서, 다시 설치하면 그대로 이어서 쓸 수 있습니다. 완전히 지우려면 그 폴더를 직접 지우세요.

## 요구 사항

- Windows 10 또는 11, x64
- SAP Cloud Integration 테넌트와 GitHub(업데이트용)에 연결되는 네트워크

---

<sub>Topper는 독립 프로젝트이며 SAP SE와 제휴하거나 SAP SE의 보증·후원을 받지 않습니다. SAP, SAP Integration Suite, SAP Cloud Integration은 SAP SE의 상표입니다.</sub>
