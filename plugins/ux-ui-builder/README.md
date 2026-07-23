# ux-ui-builder (plugin)

<p>
  <a href="./README.md">English</a> &bull;
  <a href="./README.ko.md">한국어</a>
</p>

Build frontend UI end-to-end for **web and mobile**: **measure the real render → have an
art-director agent critique the measured snapshots → iterate to elegant → hard-block the
commit until APPROVED.** Web measures via chrome-devtools; mobile detects the stack
(RN / Flutter / native iOS / Android / mobile-web) and measures via a screenshot-capable
mobile MCP, or a **CLI snapshot harness** when no MCP can. Bundles its own MCPs.

Full documentation lives at the [marketplace README](../../README.md).

## Components

| Path | Role |
|------|------|
| `.claude-plugin/plugin.json` | Manifest; bundles the `chrome-devtools`, `mobile-mcp`, `ios-simulator`, and `flutter` MCP servers |
| `hooks/hooks.json` | `PreToolUse` → runs the commit gate on every `Bash` call |
| `scripts/ui-commit-gate.sh` | Gate: `hash` \| `approve <feature> [dir]` \| hook-block (exit 2) — web + mobile file types |
| `scripts/mobile-snapshot.sh` | CLI snapshot harness: `doctor` \| `capture <ios\|android> <dir> <label>` — guaranteed real pixels |
| `agents/ux-ui-art-director.md` | The web art director — measures + critiques (Opus), never edits code |
| `agents/ux-ui-mobile-art-director.md` | The mobile art director — critiques by platform idiom (HIG / Material), never edits code |
| `skills/ux-ui-builder/SKILL.md` | The **web** measure → critique → iterate → gate loop |
| `skills/ux-ui-builder/references/*` | Web design-principles, measurement-protocol, review-rubric |
| `skills/ux-ui-builder-mobile/SKILL.md` | The **mobile** detect → measure → critique → iterate → gate loop |
| `skills/ux-ui-builder-mobile/references/backend-detection.md` | Detect the stack + pick a real-pixel measurement backend |
| `skills/ux-ui-builder-mobile/references/*` | Mobile design-principles, measurement-protocol, review-rubric |

## The commit gate

The approval is bound to a sha256 of the staged UI diff, so any further UI edit
invalidates it — the gate is non-forgeable and never stale. It fires only on UI file
types — web (`.tsx .jsx .vue .svelte .astro .css .scss .sass .less .html`) and mobile
(`.swift .kt .dart .storyboard .xib`, Android `res/layout*/**/*.xml`); bare
`.ts`/`.js`/`.java` and non-layout `.xml` are excluded. Override with the `UX_UI_GLOBS`
env var.

## Requirements

- **Web**: Node.js + local Chrome (for the bundled `chrome-devtools-mcp`), a runnable dev server.
- **Mobile**: the platform SDK for your stack — Xcode + simulators (iOS, macOS-only),
  Android SDK + emulator, or the Flutter SDK — with the app running on a booted
  device/simulator. The mobile MCPs (`@mobilenext/mobile-mcp`, `ios-simulator-mcp`,
  `dart mcp-server`) start only where their tool is installed; the `mobile-snapshot.sh`
  harness needs only `simctl`/`adb`.
- A git work tree.
