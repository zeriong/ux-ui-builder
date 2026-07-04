# ux-ui-builder (플러그인)

<p>
  <a href="./README.md">English</a> &bull;
  <a href="./README.ko.md">한국어</a>
</p>

프론트엔드 UI를 e2e로 만든다: **chrome-devtools로 실제 렌더를 실측 → `ux-ui-art-director`
에이전트가 실측 스냅샷을 비평 → 우아해질 때까지 반복 → APPROVED 전까지 커밋 하드 차단.**
Zero-config이며 브라우저 MCP를 스스로 번들한다.

전체 문서는 [마켓플레이스 README](../../README.ko.md)에 있다.

## 구성 요소

| 경로 | 역할 |
|------|------|
| `.claude-plugin/plugin.json` | 매니페스트; `chrome-devtools` MCP 서버 번들 |
| `hooks/hooks.json` | `PreToolUse` → 모든 `Bash` 호출에서 커밋 게이트 실행 |
| `scripts/ui-commit-gate.sh` | 게이트: `hash` \| `approve <feature> [dir]` \| 훅 차단(exit 2) |
| `agents/ux-ui-art-director.md` | 아트 디렉터 — 실측 + 비평(Opus), 코드 미수정 |
| `skills/ux-ui-builder/SKILL.md` | measure → critique → iterate → gate 루프 |
| `skills/ux-ui-builder/references/design-principles.md` | 정확성 + 우아함 기준(자립형) |
| `skills/ux-ui-builder/references/measurement-protocol.md` | 정확한 chrome-devtools 캡처 절차 |
| `skills/ux-ui-builder/references/review-rubric.md` | verdict 형식 + APPROVED 아티팩트 계약 |

## 커밋 게이트

승인은 스테이징된 UI diff의 sha256에 묶이므로, 이후 UI 수정은 무효화된다 — 게이트는
위조 불가하고 절대 낡지 않는다. UI 확장자(`.tsx .jsx .vue .svelte .astro .css .scss
.sass .less .html`; 순수 `.ts`/`.js` 제외)에만 발동한다. `UX_UI_GLOBS` 환경변수로 재정의한다.

## 요구 사항

Node.js + 로컬 Chrome(번들된 `chrome-devtools-mcp`용), 실행 가능한 개발 서버,
그리고 git 워크트리.
