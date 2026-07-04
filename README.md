<p align="center">
  <strong>ux-ui-builder</strong>
</p>

<p align="center">
  <strong>Build frontend UI the way a studio ships it — measured on the real render, critiqued by an art director, gated at commit.</strong>
</p>

<p align="center">
  <a href="https://github.com/zeriong/ux-ui-builder/releases"><img src="https://img.shields.io/badge/version-1.0.0-blue" alt="Version"></a>
  <a href="https://opensource.org/licenses/MIT"><img src="https://img.shields.io/badge/License-MIT-green.svg" alt="License: MIT"></a>
  <a href="https://docs.claude.com/en/docs/claude-code/plugins"><img src="https://img.shields.io/badge/Claude%20Code-Plugin-orange" alt="Claude Code Plugin"></a>
</p>

<p align="center">
  <a href="#installation">Install</a> &bull;
  <a href="#what-it-does">What it does</a> &bull;
  <a href="#the-loop">The loop</a> &bull;
  <a href="#the-commit-gate">Commit gate</a> &bull;
  <a href="#faq">FAQ</a>
</p>

<p align="center">
  <a href="README.md">English</a> &bull;
  <a href="README.ko.md">한국어</a>
</p>

---

Agents implement UI poorly when they work from imagination — invisible overflow, a missing focus ring, an unhandled empty state, a raw UUID leaking into a label. None of it shows up until you look at the real render.

**ux-ui-builder removes imagination from the loop.** Every UI change is measured on the actual rendered page with chrome-devtools, critiqued by an art-director agent against the *measured* snapshots, iterated until it is both correct and elegant, and then hard-gated: you cannot commit UI the art director has not APPROVED against the exact staged diff.

## Features

- **Measured, never imagined** — the skill drives the bundled **chrome-devtools MCP** to capture the real render: default / hover / focus / loading / empty / error / long-content across mobile / tablet / desktop, plus DOM/a11y snapshots, console + network signals, and a Lighthouse audit.
- **Art-director hard gate** — the `ux-ui-art-director` agent (Opus) critiques only the measured artifacts. Any critical/major defect → `CHANGES_REQUIRED`. It can re-measure states itself; it cannot edit code (reviewer/implementer separation).
- **Diff-bound approvals** — the approval is bound to a sha256 of the staged UI diff. Re-edit the UI and the hash changes, so the gate blocks again. "Approve once and keep editing" is structurally impossible; no stale or forged approvals.
- **Autonomous iteration** — build → measure → critique → fix → re-measure, up to 3 cycles, with no extra user prompting. Elegant frontend, first commit.
- **Zero-config** — bundles its own browser MCP and carries its own correctness + elegance bar, so it works in a project with nothing set up. If the host project *does* define design rules, those win.
- **Conservative blast radius** — the gate only fires on genuine UI extensions (`.tsx .jsx .vue .svelte .astro .css .scss .sass .less .html`); bare `.ts`/`.js` are excluded so backend-only commits are never blocked.

## Installation

### Via Claude Code plugin marketplace

1. In Claude Code, run `/plugin`.
2. Marketplaces → Add Marketplace.
3. Enter the URL: `https://github.com/zeriong/ux-ui-builder.git` (or a local path to this repo).
4. Install `ux-ui-builder`.

### Or wire it directly in `~/.claude/settings.json`

```json
{
  "extraKnownMarketplaces": {
    "ux-ui-builder": {
      "source": {
        "source": "git",
        "url": "https://github.com/zeriong/ux-ui-builder.git"
      }
    }
  }
}
```

Installing registers everything automatically: the browser MCP, the commit-gate hook, the `ux-ui-art-director` agent, and the `ux-ui-builder` skill.

## Requirements

- **Node.js** (the bundled `chrome-devtools-mcp` runs via `npx`) and a local **Chrome**.
- A runnable **dev server** for the project whose UI you are building.
- **git** work tree, and `shasum`/`sha256sum` (present on macOS/Linux by default).

## Quick Start

```
cd your-project
# In Claude Code, just build UI. When you implement or change a screen:
/ux-ui-builder
```

The skill will:

1. Self-check the browser MCP and your dev server (starts it if needed).
2. Plan a design intent for this specific feature (not a templated default).
3. Build the UI.
4. Measure the real render across the state × breakpoint matrix.
5. Hand the measurement to the art director for critique.
6. Apply fixes and re-measure until `APPROVED` (cap = 3).
7. Record the approval that unblocks your commit.

If you try to commit UI without a matching approval, the gate blocks it and tells you to run the loop.

## What it does

```
your-project/
└── .ux-ui/
    ├── measure/<feature>/        # screenshots, snapshots.md, signals.md, context.md
    └── approvals/<diff-hash>.json # the APPROVED artifact the commit gate checks
```

The plugin itself ships:

```
plugins/ux-ui-builder/
├── .claude-plugin/plugin.json          # manifest + bundled chrome-devtools MCP
├── hooks/hooks.json                    # PreToolUse → commit gate
├── scripts/ui-commit-gate.sh           # gate: hash | approve | hook-block
├── agents/ux-ui-art-director.md        # the art director (measures + critiques, Opus)
└── skills/ux-ui-builder/
    ├── SKILL.md                        # the measure → critique → iterate → gate loop
    └── references/
        ├── design-principles.md        # correctness + elegance bar (self-contained)
        ├── measurement-protocol.md     # exact chrome-devtools capture protocol
        └── review-rubric.md            # verdict format + APPROVED artifact contract
```

## The loop

| Step | Responsibility |
|------|----------------|
| 0 | **Bootstrap** — confirm the browser MCP + dev server; pick a feature slug |
| 1 | **Plan** — a compact design intent for *this* feature; avoid AI-default looks |
| 2 | **Build** — implement, reusing existing components/tokens |
| 3 | **Measure** — capture the real state × breakpoint matrix + audits (mandatory) |
| 4 | **Critique** — spawn `ux-ui-art-director` on the measured artifacts (hard gate) |
| 5 | **Iterate** — apply fixes, go back to step 3, re-review (cap = 3) |
| 6 | **Record approval** — only on APPROVED; unblocks the commit for this exact diff |

Measurement is never optional and never faked. **No screenshot → no review → no commit.**

## The commit gate

A `PreToolUse` hook runs `ui-commit-gate.sh` before every `Bash` call. It:

1. Allows anything that is not a `git commit` (fast path).
2. Allows commits with no staged UI files.
3. For a UI commit, computes a sha256 of the staged UI diff and looks for
   `.ux-ui/approvals/<hash>.json` with `verdict: APPROVED`.
4. If found → allow. Otherwise → **exit 2**, blocking the commit with a message telling
   you to run the loop.

Because the approval is bound to the diff hash, any further UI edit invalidates it —
the gate is non-forgeable and never stale.

Override which extensions count as UI with the `UX_UI_GLOBS` env var. Artifacts live
under `.ux-ui/`; add it to `.gitignore` if you don't want to commit them.

## FAQ

**Why not just let the model eyeball a screenshot it took?**
Because "took a screenshot once" isn't a discipline. This plugin *mandates* the full state × breakpoint matrix, a11y snapshots, and console/network/Lighthouse signals, then blocks the commit until an independent art-director agent signs off on those artifacts. Enforcement, not vibes.

**Does this rebuild the browser automation as a custom MCP?**
No. Browser automation already exists as `chrome-devtools-mcp`, which this plugin bundles. The value added is the *orchestration and enforcement* — measure → critique → iterate → gate — which lives in a skill + agent + hook, because an MCP server cannot spawn Claude Code subagents or drive a review loop.

**Why an art director instead of just the main model?**
Separation. The building agent is invested in its own work; a fresh agent judging only the measured artifacts, unable to edit the code, catches what the builder rationalizes away. It's the same reason studios have a review step.

**Will it block my backend commits?**
No. The gate only triggers on UI file extensions and deliberately excludes bare `.ts`/`.js`. Backend-only commits pass untouched.

**Can I approve once and keep editing?**
No — that's the point. The approval is bound to the staged UI diff hash. Change one line of UI and the hash no longer matches, so the gate blocks again until you re-run the loop.

**What if it can't reach the dev server or Chrome?**
It stops and tells you, rather than falling back to reviewing imaginary states. A broken environment is a hard stop, by design.

## License

MIT. See [LICENSE](./LICENSE).

## Acknowledgments

The measure-then-critique discipline draws on the `frontend-design` skill (aesthetic direction) and the `chrome-devtools-mcp` plugin (browser measurement). The hard-gate and diff-bound-approval pattern follows the review-gate design from the author's harness-engineering work.
