# SpaceView

> [English](./README.md) | **한국어**

**소스 코드**, **JSON / JSONC / JSONL**, **Markdown** 파일을 Finder에서 스페이스바 한 번으로 깔끔하게 미리보고 바로 복사할 수 있는 **100% 오프라인 macOS Quick Look & 썸네일 확장 프로그램**입니다.

[![macOS 14+](https://img.shields.io/badge/macOS-14.0%2B-blue)](#시스템-요구-사항)
[![Universal Binary](https://img.shields.io/badge/Architecture-Apple%20Silicon%20%2B%20Intel-brightgreen)](#다운로드)
[![Apple Notarized](https://img.shields.io/badge/Apple-Notarized%20%26%20Sandboxed-success)](#보안-및-오프라인-검증)

---

## 다운로드

Apple Developer ID 서명 및 공증(Notarization)이 완료된 최신 유니버설 `.dmg`를 **[GitHub Releases](https://github.com/jhk0530/SpaceView/releases/latest)**에서 다운로드하세요.

### 시스템 요구 사항
- macOS 14.0 (Sonoma) 이상
- Apple Silicon (`arm64`) 및 Intel (`x86_64`) Mac 모두 지원 (Universal Binary)

---

## 주요 기능

- **단일 통합 Quick Look 익스텐션**
  - 하나의 미리보기 확장(`SpaceView Previewer`)과 하나의 썸네일 확장(`SpaceView Thumbnailer`)이 100여 종의 코드·JSON·Markdown 파일을 자동으로 판별해 렌더링합니다.
- **60여 종 프로그래밍 언어 문법 강조**
  - Highlight.js 기반 라이트/다크 테마(시스템 모드 자동 연동 지원)와 줄 번호(Line Numbers) 표시를 지원합니다.
- **JSON / JSONC / JSONL 구조화 뷰어**
  - 키 순서 보존 파서로 주석 포함 `JSONC` 및 로그 스트림 `JSONL`/`NDJSON`을 지원하며, `2/4/8칸 들여쓰기` 또는 `테이블 열 정렬(Tabulated)` 모드, `true`/`false`/`null` 배지, 구문 오류 시 원본 문법 강조 폴백을 제공합니다.
- **Markdown + YAML Front Matter + 코드 블록 테마 연동**
  - GFM 표, 체크리스트(`☐`/`☒`), `<kbd>` 단축키 배지, 상단 YAML Front Matter 표를 렌더링하며, 문서 내 코드 블록(```` ``` ````)에 사용자가 선택한 코드 테마를 동일하게 적용합니다.
- **미리보기 창 스마트 복사 (Smart Copy)**
  - Quick Look 창 우측 상단의 플로팅 **복사 / 선택 복사** 버튼, `⌘C` / `⌘A` 단축키, 우클릭 메뉴를 지원합니다.
  - 줄 번호가 켜진 코드를 복사해도 줄 번호가 자동 제거되며, JSON 불리언/null 배지나 Markdown 줄바꿈도 깨끗한 텍스트로 클립보드에 복사됩니다.
- **실시간 라이브 프리뷰 설정 앱**
  - 글꼴, 크기, 줄 간격, 여백, 색상을 바꿀 때마다 우측 미리보기 창에서 즉시 결과를 확인할 수 있습니다.

---

## 설치 방법

1. 다운로드한 `SpaceView-x.y.z-universal.dmg` 파일을 엽니다.
2. **SpaceView.app**을 **응용 프로그램(Applications)** 폴더로 드래그합니다.
3. `/Applications/SpaceView.app`을 **1회 실행**하여 Quick Look 확장을 등록합니다.
4. **시스템 설정 → 일반 → 로그인 항목 및 확장 프로그램 → 훑어보기(Quick Look)**에서 `SpaceView`가 켜져 있는지 확인합니다.
5. Finder에서 코드·JSON·Markdown 파일을 선택하고 **Space 키**를 누릅니다.

> **참고:** 이전 캐시가 남아 있다면 앱 하단의 **Quick Look 새로고침** 버튼을 누르거나 터미널에서 `qlmanage -r`을 실행하세요.

---

## 보안 및 오프라인 검증

SpaceView는 **100% 오프라인**으로 동작하며 macOS **App Sandbox** 및 **Hardened Runtime**으로 보호됩니다.
호스트 앱과 두 Quick Look 확장 모두 네트워크 권한(`com.apple.security.network.client`)을 요청하지 않으므로, 미리보는 파일 내용이 외부로 전송될 수 없습니다.

설치 후 터미널에서 공증 상태와 권한을 직접 검증할 수 있습니다:

```bash
# 1. Apple 공증 및 Gatekeeper 통과 여부 확인
spctl --assess --type execute -vv /Applications/SpaceView.app

# 2. App Sandbox 권한 확인 (네트워크 권한 부재 검증)
codesign -d --entitlements - /Applications/SpaceView.app
codesign -d --entitlements - "/Applications/SpaceView.app/Contents/PlugIns/SpaceView Previewer.appex"
codesign -d --entitlements - "/Applications/SpaceView.app/Contents/PlugIns/SpaceView Thumbnailer.appex"

# 3. 다운로드한 DMG SHA-256 무결성 검증
shasum -a 256 -c SpaceView-1.0.0-universal.dmg.sha256
```

---

## 버그 제보 및 기능 제안

이 저장소는 SpaceView의 공식 릴리즈 배포 및 이슈 트래커입니다.
- 미리보기가 되지 않는 파일 확장자나 버그를 발견하면 [Issues](https://github.com/jhk0530/SpaceView/issues/new/choose)에 남겨주세요.

---

## 라이선스 및 오픈소스 고지

- SpaceView 바이너리 배포 조건은 [LICENSE.md](./LICENSE.md)를 참고하세요.
- SpaceView는 Tony Smith(`@smittytone`)의 [PreviewCode](https://github.com/smittytone/PreviewCode), [PreviewJson](https://github.com/smittytone/PreviewJson), [PreviewMarkdown](https://github.com/smittytone/PreviewMarkdown), [HighlighterSwift](https://github.com/smittytone/HighlighterSwift) (MIT), [Highlight.js](https://highlightjs.org) (BSD 3-Clause), [markdown-it](https://github.com/markdown-it/markdown-it) (MIT), [YamlSwift](https://github.com/behrang/YamlSwift) (MIT) 오픈소스 프로젝트에 기반하여 제작되었습니다.
- 전체 저작권 표기와 라이선스 전문은 [THIRD_PARTY_LICENSES.md](./THIRD_PARTY_LICENSES.md) 및 앱 내(`SpaceView → 오픈소스 라이선스 및 보안 정보…`)에서 확인할 수 있습니다.
