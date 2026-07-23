# ux-ui-builder (플러그인)

<p>
  <a href="./README.md">English</a> &bull;
  <a href="./README.ko.md">한국어</a>
</p>

프론트엔드 UI를 **웹과 모바일** 모두 e2e로 만든다: **실제 렌더를 실측 → 아트 디렉터
에이전트가 실측 스냅샷을 비평 → 우아해질 때까지 반복 → APPROVED 전까지 커밋 하드 차단.**
웹은 chrome-devtools로 실측하고, 모바일은 스택(RN / Flutter / 네이티브 iOS / Android /
모바일 웹)을 감지해 스크린샷 가능한 모바일 MCP로 실측하며, 그런 MCP가 없으면 **CLI 스냅샷
하네스**로 실측한다. MCP들을 스스로 번들한다.

전체 문서는 [마켓플레이스 README](../../README.ko.md)에 있다.

## 구성 요소

| 경로 | 역할 |
|------|------|
| `.claude-plugin/plugin.json` | 매니페스트; `chrome-devtools`·`mobile-mcp`·`ios-simulator`·`flutter` MCP 서버 번들 |
| `hooks/hooks.json` | `PreToolUse` → 모든 `Bash` 호출에서 커밋 게이트 실행 |
| `scripts/ui-commit-gate.sh` | 게이트: `hash` \| `approve <feature> [dir]` \| 훅 차단(exit 2) — 웹+모바일 파일 유형 |
| `scripts/mobile-snapshot.sh` | CLI 스냅샷 하네스: `doctor` \| `capture <ios\|android> <dir> <label>` — 실제 픽셀 보장 |
| `agents/ux-ui-art-director.md` | 웹 아트 디렉터 — 실측 + 비평(Opus), 코드 미수정 |
| `agents/ux-ui-mobile-art-director.md` | 모바일 아트 디렉터 — 플랫폼 관례(HIG / Material) 기준 비평, 코드 미수정 |
| `skills/ux-ui-builder/SKILL.md` | **웹** measure → critique → iterate → gate 루프 |
| `skills/ux-ui-builder/references/*` | 웹 design-principles·measurement-protocol·review-rubric |
| `skills/ux-ui-builder-mobile/SKILL.md` | **모바일** detect → measure → critique → iterate → gate 루프 |
| `skills/ux-ui-builder-mobile/references/backend-detection.md` | 스택 감지 + 실제 픽셀 측정 백엔드 선택 |
| `skills/ux-ui-builder-mobile/references/*` | 모바일 design-principles·measurement-protocol·review-rubric |

## 커밋 게이트

승인은 스테이징된 UI diff의 sha256에 묶이므로, 이후 UI 수정은 무효화된다 — 게이트는
위조 불가하고 절대 낡지 않는다. UI 파일 유형 — 웹(`.tsx .jsx .vue .svelte .astro .css
.scss .sass .less .html`)과 모바일(`.swift .kt .dart .storyboard .xib`, Android
`res/layout*/**/*.xml`)에만 발동하며, 순수 `.ts`/`.js`/`.java`와 레이아웃이 아닌 `.xml`은
제외된다. `UX_UI_GLOBS` 환경변수로 재정의한다.

## 요구 사항

- **웹**: Node.js + 로컬 Chrome(번들된 `chrome-devtools-mcp`용), 실행 가능한 개발 서버.
- **모바일**: 스택별 플랫폼 SDK — Xcode + 시뮬레이터(iOS, macOS 전용), Android SDK +
  에뮬레이터, 또는 Flutter SDK — 및 부팅된 기기/시뮬레이터에서 실행 중인 앱. 모바일
  MCP(`@mobilenext/mobile-mcp`, `ios-simulator-mcp`, `dart mcp-server`)는 해당 도구가
  설치된 환경에서만 기동하며, `mobile-snapshot.sh` 하네스는 `simctl`/`adb`만 있으면 된다.
- git 워크트리.
