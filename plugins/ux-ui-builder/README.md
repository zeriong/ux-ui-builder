# ux-ui-builder (plugin)

<p>
  <a href="./README.md">English</a> &bull;
  <a href="./README.ko.md">한국어</a>
</p>

Build frontend UI end-to-end: **measure the real render with chrome-devtools → have the
`ux-ui-art-director` agent critique the measured snapshots → iterate to elegant →
hard-block the commit until APPROVED.** Zero-config; bundles its own browser MCP.

Full documentation lives at the [marketplace README](../../README.md).

## Components

| Path | Role |
|------|------|
| `.claude-plugin/plugin.json` | Manifest; bundles the `chrome-devtools` MCP server |
| `hooks/hooks.json` | `PreToolUse` → runs the commit gate on every `Bash` call |
| `scripts/ui-commit-gate.sh` | Gate: `hash` \| `approve <feature> [dir]` \| hook-block (exit 2) |
| `agents/ux-ui-art-director.md` | The art director — measures + critiques (Opus), never edits code |
| `skills/ux-ui-builder/SKILL.md` | The measure → critique → iterate → gate loop |
| `skills/ux-ui-builder/references/design-principles.md` | Correctness + elegance bar (self-contained) |
| `skills/ux-ui-builder/references/measurement-protocol.md` | Exact chrome-devtools capture protocol |
| `skills/ux-ui-builder/references/review-rubric.md` | Verdict format + APPROVED artifact contract |

## The commit gate

The approval is bound to a sha256 of the staged UI diff, so any further UI edit
invalidates it — the gate is non-forgeable and never stale. It fires only on UI file
extensions (`.tsx .jsx .vue .svelte .astro .css .scss .sass .less .html`; bare
`.ts`/`.js` excluded). Override with the `UX_UI_GLOBS` env var.

## Requirements

Node.js + local Chrome (for the bundled `chrome-devtools-mcp`), a runnable dev server,
and a git work tree.
