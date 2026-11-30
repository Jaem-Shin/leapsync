# LeapSync — 외장 드라이브 하나로 이어 가는 Claude 작업

**[English README](README.md)**

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/images/leapsync-lockup-reverse.svg">
  <img src="docs/images/leapsync-lockup.svg" alt="LeapSync" width="360">
</picture>

**다음 PC로 건너가서 그대로 이어서.** 프로젝트는 외장 드라이브에 두고, Claude Code 대화 기록·자동 메모리·Claude 데스크톱 앱의 세션 목록은 LeapSync가 드라이브와 PC 사이에서 옮깁니다. 집 PC에서 하던 대화를, 드라이브를 회사 PC에 꽂고 같은 세션에서 이어 갑니다.

> LeapSync는 Anthropic과 관계없는 독립 프로젝트입니다. Claude는 Anthropic의 상표입니다.

<p>
  <img src="docs/images/window-light.png" alt="LeapSync 밝은 화면" width="380">
  <img src="docs/images/window-dark.png" alt="LeapSync 어두운 화면" width="380">
</p>

## 이런 분께

- 집 PC와 회사 PC, 데스크톱과 노트북처럼 두 곳 이상에서 Claude Code를 씁니다.
- 클라우드가 아니라 내 PC에서 도는 세션을 쓰고, 프로젝트는 외장 드라이브에 들고 다닙니다.
- 어제 다른 PC에서 하던 대화를 오늘 그 자리에서 그대로 이어 가고 싶습니다.

집과 회사를 오가며 쓰려고 만든 도구입니다.

## 하는 일

| 버튼 | 하는 일 |
| --- | --- |
| **작업 시작** | 드라이브의 대화 기록·메모리·앱 세션 목록을 이 PC로 가져오고 Claude 앱을 켭니다 |
| **작업 종료** | Claude 앱이 꺼지길 기다렸다가 드라이브에 저장하고, 드라이브를 안전하게 꺼냅니다 |
| **사용 중** | 꺼내기가 막히면 드라이브를 쓰고 있는 프로그램을 찾아 보여 주고 닫습니다 |

- 드라이브 문자가 PC마다 달라도 됩니다 (집 E:, 회사 F:). 경로를 알아서 바꿔 적습니다.
- 아무것도 지우지 않습니다. 덮어쓰기 전에 백업하고, 같은 파일이면 더 최근 것이 이깁니다.
- 설치 프로그램이 없습니다. `LeapSync.exe` 하나를 드라이브에 두면 됩니다.
- 밝은 화면·어두운 화면. 기본은 Windows 설정을 따릅니다.

## 준비

- Windows 10 또는 11
- Claude 데스크톱 앱 설치, 로그인, **Code** 탭을 한 번 열기
- 외장 드라이브 (USB 메모리, 외장 SSD·HDD)

## 처음 한 번

1. [Releases](https://github.com/Jaem-Shin/leapsync/releases)에서 **LeapSync-x.y.z.zip**을 받아 **LeapSync.exe**를 외장 드라이브에 복사합니다.
2. 실행하면 “새 작업 공간을 만듭니다”가 뜹니다. **만들기**.
   드라이브 맨 위에서 실행하면 `Workspace` 폴더를 만듭니다.
3. 이 PC 이름을 정합니다 (예: 집 PC). 바탕화면 바로가기도 만들 수 있습니다.

LeapSync는 코드 서명이 없어서 “Windows의 PC 보호” 창이 뜰 수 있습니다. **추가 정보 → 실행**을 누릅니다.

<p>
  <img src="docs/images/first-run-light.png" alt="처음 실행" width="380">
</p>

## 매일

| 언제 | 순서 |
| --- | --- |
| 시작 | 드라이브 꽂기 → LeapSync → **작업 시작** |
| 끝 | LeapSync → **작업 종료** → “드라이브를 뽑아도 됩니다” → 뽑기 |

프로젝트는 작업 공간 폴더 안에 두고, Claude는 그 안의 폴더에서 엽니다. 작업 공간 밖에서 연 대화는 옮겨지지 않습니다.

하루는 이렇게 지나갑니다.

1. 아침, 회사 PC에 드라이브를 꽂고 **작업 시작**. 어젯밤 집에서 하던 대화가 Claude 앱 사이드바에 그대로 있습니다.
2. 퇴근할 때 **작업 종료**. Claude 앱을 닫으면(창의 **Claude 끄기**로 닫아도 됩니다) 오늘 한 대화를 드라이브에 저장하고 드라이브를 꺼냅니다.
3. 집 PC에 꽂고 다시 **작업 시작**. 회사에서 하던 세션을 골라 이어서 씁니다.

왼쪽이 작업 시작, 오른쪽이 작업 종료입니다. 그림 아래 자막에 단계마다 무엇을 하는지 나오고, 창에서 진하게 보이는 버튼이 지금 누를 차례입니다.

<p>
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="docs/images/demo-start-dark.gif">
    <img src="docs/images/demo-start-light.gif" alt="작업 시작: 회사에서 작업을 마친 드라이브를 집 PC에 꽂고 작업 시작을 누르면, 대화 기록과 앱 세션 목록을 가져오고 Claude 앱을 켠다" width="400">
  </picture>
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="docs/images/demo-end-dark.gif">
    <img src="docs/images/demo-end-light.gif" alt="작업 종료: Claude 앱이 꺼지길 기다렸다가 대화 기록과 앱 세션 목록을 드라이브에 저장하고 드라이브를 꺼낸다" width="400">
  </picture>
</p>

## 다른 PC에서 처음

1. Claude 데스크톱 앱을 설치하고 로그인한 뒤 Code 탭을 한 번 엽니다.
2. 드라이브의 **Workspace\LeapSync.exe**를 엽니다.
3. **PC 미등록**을 눌러 이 PC 이름을 정하고 **작업 시작**.

## 옮겨지는 것

| 옮겨짐 | 안 옮겨짐 |
| --- | --- |
| 작업 공간 안에서 연 Claude Code 대화 기록과 자동 메모리, 데스크톱 앱 세션 목록 | 앱 로그인(PC마다 따로), 앱 설정, 작업 공간 밖에서 연 대화 |

## 알아 둘 것

- 데스크톱 앱 세션 목록 옮기기는 앱의 로컬 파일을 다룹니다. Anthropic이 공식으로 지원하는 방식이 아니라서, 앱이 업데이트되면 안 될 수 있습니다. 대화 기록은 그래도 드라이브에 남습니다.
- 한 번에 한 PC에서만 작업합니다. **작업 종료** 없이 뽑으면 그 PC에서 한 대화는 아직 드라이브에 없습니다. 파일은 괜찮습니다.
- 대화 기록이 드라이브에 그대로 저장됩니다. 드라이브 암호(BitLocker To Go 등)를 권합니다.
- LeapSync는 자기 자료를 작업 공간의 `_claude` 폴더에 둡니다. 손으로 고치지 않습니다.

## 새 버전 · 그만 쓰기

- **새 버전**: 작업 공간의 `LeapSync.exe`를 새것으로 바꿉니다. 나머지는 다음 실행 때 저절로 바뀝니다.
- **그만 쓰기**: 바탕화면 바로가기와 `%LOCALAPPDATA%\LeapSync` 폴더를 지웁니다. 작업 공간 폴더는 그대로 남습니다.

## 라이선스

[PolyForm Noncommercial License 1.0.0](LICENSE.txt). 개인·비상업 목적은 무료로 쓰고 고칠 수 있습니다. 상업 목적은 https://aselp.com/about/#contact 로 문의해 주세요.

---

LeapSync by [aselp](https://aselp.com)
