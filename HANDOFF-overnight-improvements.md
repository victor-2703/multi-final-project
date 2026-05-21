# Handoff — `overnight-improvements` branch

> **For the next Claude session.** Read this file first, then read `CLAUDE.md` (root) for the project's core principles. The user is Julian, a high-school student building this for a final project; the audience is high-school students seeing these ideas for the first time.

## Where you are

- **Repo:** `https://github.com/jweivy/multi-final-project` (public)
- **Worktree:** `C:\Users\jweiy\Documents\Claude-Projects\calc-volumes-3d-overnight` (this is the directory you're in)
- **Branch:** `overnight-improvements`
- **HEAD:** `0c9d395 feat: play buttons + divergence rebuild`
- **Parent on main:** `7f58163` (where main was when the branch was cut)
- **Open PR:** [#7 — Overnight build: 11 new multivariable calculus explorers](https://github.com/jweivy/multi-final-project/pull/7), `MERGEABLE`, not yet merged
- **Local and remote are in sync** — nothing uncommitted, nothing unpushed

The main repo at `C:\Users\jweiy\Documents\Claude-Projects\calc-volumes-3d` is the original checkout on `main`. Don't edit it directly; work in the worktree.

## What's been built on this branch

Two commits, in order:

### Commit 1 — `83237a7 feat: 11 new multivariable calculus explorers`

Eleven new self-contained HTML files at the repo root, each a single-page interactive explorer matching the existing aesthetic (dark bg, Georgia serif, gold/blue/rose tokens, Three.js r160 + KaTeX 0.16.9 from CDNs, no build step):

| File | Concept | Key idea |
|---|---|---|
| `dot.html` | dot product `a · b` | projection shadow + angle arc |
| `cross.html` | cross product `a × b` | parallelogram + right-hand rule |
| `curl.html` | curl `∇ × F` (2D) | paddle-wheel probe in vector field |
| `divergence.html` | divergence `∇ · F` (2D) | rebuilt in commit 2; see below |
| `line-integral.html` | `∫_C F · dr` | particle along path, live work accumulator |
| `streamlines.html` | vector field flow | many particles, click to seed, stagnation points |
| `parametric.html` | `r(u,v)` surfaces | iso-curves, tangent rails, normal vector |
| `tangent-plane.html` | local linear approximation | plane + slope rails, predicted vs actual readout |
| `gradient-descent.html` | rolling ball on `z = f(x,y)` | 2D contour-projection inset |
| `double-integral.html` | Riemann sum prisms | signed-volume coloring |
| `lagrange.html` | Lagrange multipliers | gradients flash parallel at tangency |

Landing `index.html` got 11 new cards (inline SVG previews matching the polar/contour style).

Conventions doc the build agents followed: `docs/superpowers/specs/OVERNIGHT-CONVENTIONS.md` — read it before adding any new explorer, since it captures the shared CSS tokens, importmap, grid-row pins, KaTeX rules, and no-bare-`x^n` / no-`e-7`-in-UI rules.

### Commit 2 — `0c9d395 feat: play buttons + divergence rebuild`

Added a `▶ play / ⏸ pause / ↺ reset` button trio plus a `slow / normal / fast` speed dropdown to six pages, and rebuilt the divergence page based on Julian's feedback that the original was hard to interpret.

| Page | What Play does |
|---|---|
| `dot.html` | rotates **b** around **a**; `a·b` oscillates `+|a||b| → 0 → −|a||b| → 0` |
| `cross.html` | rotates **b**; parallelogram area grows `0 → max → 0`; cross arrow flips at 180° |
| `double-integral.html` | sweeps `N, M` from 2 to 30; Riemann sum converges visibly to the true value |
| `parametric.html` | serpentine raster-scan across `(u, v)` domain; tangent rails and normal rotate |
| `tangent-plane.html` | probe orbits a 1.5-radius circle; tangent plane visibly tilts to track local slope |
| `lagrange.html` | probe sweeps along the constraint curve; gradient arrows snap parallel at each optimum |

**Auto-pause rule:** every play loop pauses immediately when the user touches a slider, switches a preset, or hits the canvas. User input always wins.

**Divergence rebuild** — the old page had two side-by-side panes (heatmap + a "fluid patch" with drifting dots) that never made the area-change-rate idea concrete. New design:

- Single full-width pane (right pane removed entirely).
- A gold blob at the probe location: 60 dots scattered uniformly inside a circle of radius `r₀ = 0.35`.
- Click `▶ play`: the dots drift along **F** via explicit Euler for `0.8 / 1.5 / 3.0 s` (duration dropdown). A rose convex hull tracks the deforming boundary live.
- When the animation finishes: both the gold "before" circle and the rose "after" hull stay visible side by side. A big readout shows:
  ```
  area: π·r₀² = X → Y  (× ratio in T s)
  measured div ≈ ln(ratio) / T = ±Z
  analytic div at probe = ±W
  ```
- Radial outflow → blob grows. Sink → shrinks. Rotation, channel → area stays constant. "Divergence = rate of area change" is now literal instead of decorative.

## What runs locally

```bash
# from the worktree
py -3.13 -m http.server 8765 --directory .
# then open http://localhost:8765/
```

If port 8765 is busy, Julian sometimes has a leftover server from a prior session — kill it first:
```bash
powershell -Command "Get-NetTCPConnection -LocalPort 8765 -ErrorAction SilentlyContinue | ForEach-Object { Stop-Process -Id \$_.OwningProcess -Force -ErrorAction SilentlyContinue }"
```

**Don't use the Claude Code preview tool** for verification — it picks up the parent `trading-bot/.claude/launch.json` config that points at the MAIN repo, not this worktree, and you'll waste time fighting it. The `.claude/launch.json` inside this worktree has been written but the preview tool ignores it. Either:
- Start a Bash background server on 8765 and use `curl` for HTTP-level smoke tests
- Tell Julian to open it in a real browser (which is the only reliable way to verify the WebGL canvases anyway — the preview screenshot tool hangs against constantly-redrawing rAF loops, per a known quirk documented in `CLAUDE.md`)

## What's known to be solid

- All 11 new pages return HTTP 200, sizes 27–47 KB (one self-contained file each).
- Every new page logs `[<feature>] all N tests passed` to the console at load via an inline IIFE. If a self-test starts failing, the math is probably broken.
- Static verification subagent already swept the originals and fixed two issues (duplicate `id` on `divergence.html`, raw `e-`notation in `lagrange.html`'s `fmt()`).
- Index landing page renders all 16 cards (5 original + 11 new) in the 3-column grid.
- Both commits are pushed; PR #7 is open and mergeable.

## What hasn't been verified in a real browser

The play buttons and the divergence rebuild were written by parallel Sonnet subagents in the most recent session. Static HTTP smoke tests pass (all 200, sizes grew by 2–6 KB each as expected from adding a play block). What was **not** tested:

- That the Play animations actually run smoothly in a real browser without stuttering
- That the auto-pause-on-slider-touch behavior actually fires on every slider for each page
- That the divergence blob's convex hull renders correctly for the more exotic presets (`channel`, `sourceSink`, `custom`)
- That the `Reset` button on each page returns to the right state (rather than e.g. snapping to a default that drifts away from the active preset)

**First job for the next session:** ask Julian if he's tested the second commit in a browser, and if not, walk through the seven pages with him.

## Known gotchas to remember

These are pulled from `CLAUDE.md` and the conventions doc — the most painful gotchas only:

1. **Pin every `#app > *` child with `grid-row: N`.** The CSS uses an explicit-row grid because `#customForm` toggles `display: none`. Without explicit row numbers, the scene-wrap collapses to ~1px when the form is hidden. There's a comment in `contour.html` explaining this. If you add a new direct child of `#app`, give it an explicit `grid-row`.
2. **Never show bare `x^n` or `1.7e-7` in the UI.** Use KaTeX (via the `renderMath` wrapper in `series.html`) for math, or `prettyNumber()` / `decimalLatex()` for inline numbers. The `lagrange.html` page had to be fixed for this once already.
3. **Math z-up:** `camera.up.set(0, 0, 1)` everywhere. Math feels weird with default y-up.
4. **No `eval()`.** Use `new Function('x', 'with (Math) { return (...); }')` — the pattern is in `shell.html`. Rewrites `^` → `**` and `π` → `pi` so kids can write power notation naturally.
5. **No npm, no bundlers, no frameworks.** Three.js from `unpkg`, KaTeX from `jsdelivr`. If you need another library, add it the same way.
6. **The Bash tool runs Git Bash, not PowerShell.** PowerShell cmdlets fail with exit 127 — either use POSIX equivalents or wrap with `powershell -Command "..."`.
7. **Don't push to `main` directly.** Workflow is feature branch → PR → merge. The current branch is `overnight-improvements`; further work should either add commits here (if it's part of the same conceptual change) or branch off again.

## Things Julian might ask for next

In rough order of likelihood, based on the conversation history:

1. **Browser verification** of the play buttons and divergence rebuild. Walk through each page with him in a real browser; fix any animation glitches or auto-pause bugs.
2. **Preview images** for the eleven new cards on `index.html`. Currently they're inline SVG illustrations; he may eventually want real screenshots captured from the canvases (the existing `shell-preview.png`, `washer-preview.png`, `series-preview.png` are the precedent).
3. **More features.** Concepts not yet covered: directional derivatives, surface integrals / flux, Stokes' theorem (closing the loop with line-integral.html), implicit surfaces, coordinate transforms (polar / cylindrical / spherical). The brainstorm in the previous session also flagged a flux-across-boundary view for divergence as a possible toggle (Gauss-theorem preview) but it was deferred in favor of the blob deformation.
4. **Merge PR #7 into main.** He said "I should wake up tomorrow to a fully built out five to seven different feature sites" — the work shipped at 11, then 7 more pages got upgraded; the PR is ready. Don't merge without explicit approval per the project workflow.
5. **Update `index.html` card text / formulas** if any of the explorers' framing needs to change.
6. **Brainstorming a new concept page** — if so, follow `superpowers:brainstorming` first, then plan with `superpowers:writing-plans`, then implement. The conventions doc at `docs/superpowers/specs/OVERNIGHT-CONVENTIONS.md` is the shared brief for any new explorer.

## How to dispatch parallel agents (the proven pattern)

The two waves on this branch were built by parallel Sonnet subagents. If Julian asks for more features:

- Dispatch one `general-purpose` agent per new HTML file using `model: sonnet`
- Run them with `run_in_background: true` from a single message
- Each prompt must reference `docs/superpowers/specs/OVERNIGHT-CONVENTIONS.md` and the closest sibling page for visual style
- Static verification subagent at the end (the prompt for that one is in this session's transcript) catches most issues without needing a browser

## Files you should read

In this order:

1. `HANDOFF-overnight-improvements.md` (this file)
2. `CLAUDE.md` (project root) — core principles, conventions, gotchas
3. `docs/superpowers/specs/OVERNIGHT-CONVENTIONS.md` — overnight-build conventions
4. The page Julian is asking about, plus `contour.html` (closest sibling for any 2D scalar-field page) and `parametric.html` or `shell.html` (closest sibling for any 3D-mesh page)

Don't try to read all 11 new HTML files up front — each is 27–47 KB and self-contained. Read on demand.

---

*Generated 2026-05-20, branch `overnight-improvements` at `0c9d395`.*
