# Session handoff: sudoku-grove
Last updated: 2026-11-15

## Trajectory
- Project created by the Greeter; Peter decided audience, hosting, features, brand, stack, licence and route (all recorded in `AGENTS.md`).
- Built v1 on `main` (merge `8f82503`), public repo https://github.com/Adrixan/sudoku-grove:
  - Engine (`src/engine/`): bitmask solver proves uniqueness; techniques hidden/naked single, pointing, claiming, naked/hidden pair and triple, X-Wing, XY-Wing, Swordfish; rater (leicht/mittel/schwer/experte = hardest technique needed); deterministic generator (symmetric removal, asymmetric second pass when too easy). Node timing: schwer p95 about 1.1 s, the others under 0.2 s.
  - Game reducer (notes, undo/redo, peer-note cleanup, completion) and hints with German explanations that use the player's notes; wrong entries and wrong notes are flagged first.
  - UI: ARIA grid with roving tabindex, hidden-text accessible names, live region, keyboard (arrows, 1-9, Shift+digit or N for notes, Del, Ctrl+Z/Y, H), touch pad with remaining counts, timer (pauses while hidden), daily puzzle (Europe/Vienna date; Mo/Di leicht, Mi/Do mittel, Fr/Sa schwer, So experte), generation in a Web Worker with main-thread fallback, validated localStorage save, theme key shared with lernspiele (`lernspiele-theme`).
  - Build: CSP meta injected at build time; `dist/sw.js` generated with a precache list and content-hash version, deletes only `sudoku-grove-*` caches.
- Verified: 40 Vitest tests, strict `tsc`, `npm audit` clean, Playwright e2e on the build served under `/teens/sudoku/` (play, hints, win, daily, offline reload, mobile without overflow, no console errors, no external requests), axe-core WCAG 2.2 AA with 0 violations in dark and light at 1280 and 390 px.
- Test tooling (local, `.scratch/` is git-ignored): `.scratch/e2e.cjs`, `.scratch/axe.cjs`, `.scratch/timing.ts`. Run browser scripts with `NODE_PATH=$(npm root -g)/@playwright/mcp/node_modules`, Chromium `/usr/bin/chromium`, build served by `python3 -m http.server 8765` from `.scratch/site` (symlink `teens/sudoku` to `dist`). The accessibility MCP cannot inject axe because of the CSP; use `.scratch/axe.cjs` (bypassCSP, axe from `~/code/in-memoriam-pascal/node_modules`).

## 2026-11-03 later: Informatik-Einblicke, Lernbereich, live
- Live at https://lernspiele.aufner.org/teens/sudoku/ (lernspiele releases `20261103204544-117624`, then `20261103205921-190890` with sudoku-grove `1cdaa43`; 817 files SHA-256 verified, all 31 routes HTTP 200; the four sudoku pages checked with curl and a desktop UA).
- Solver and generator emit trace events (`traceSearch`, `traceAttempt`, `generateWithInfo`); worker kind `lab` returns them for the demos.
- Game: "Informatik-Blick" is a setting (off by default, remembered); hint panel links to `techniken.html#<technique>`; footer links the learning area.
- Learning area: `info.html` (background and demos, sources verified with pho-research), `techniken.html` (examples from `src/info/technique-examples.json`, `npm run examples`), `programmieren.html` (snippets injected at build from `tutorial/sudoku-tutorial.js`, tested).
- Verified: 61 Vitest tests, tsc, npm audit clean, Playwright checks (`.scratch/learn.cjs`, `.scratch/info.cjs`, `.scratch/e2e.cjs`), axe WCAG 2.2 AA 0 violations on all four pages in dark 1280 px and light 390 px, offline load of all pages.
- Standing order: publish after every verified change (`AGENTS.md` Release; now also a global rule in `~/.config/ai/AGENTS.md`).

## 2026-11-04: CI, release notify, blockers, rule files
- GitHub Actions in this repo: `ci.yml` (audit, typecheck, tests, build; green on `main`), `notify-site-release.yml` (after green CI on `main`; skips while `LERNSPIELE_DISPATCH_TOKEN` is unset), Dependabot (npm and actions, 1-day cooldown; no updates pending).
- lernspiele `release.yml` now clones Cast-Game and sudoku-grove too (merge `af2ce4a`); its actions are still on `@v4` majors (upgrade = major change, needs Peter's approval).
- Hints for hidden and naked singles outline the blocking digits (`hintBlockers`), in the game and in `techniken.html`. Released: lernspiele `20261104080134-342333` (sudoku-grove `71e9b47`), 820 files match, 31 routes HTTP 200, live page checked in a browser with desktop UA.
- Global rules plus knowledge map now 23 364 bytes (under the 24 KB Antigravity cap): ten verbose map entries condensed, full texts under "Full text moved from the map (2026-11-04)" in the details file; backups of the old files in `.scratch/`.

## Open decisions (Peter)
- Create `LERNSPIELE_DISPATCH_TOKEN` and the lernspiele Actions secrets to automate releases (until then: `npm run release` in lernspiele by hand).
- Approve the major upgrade of lernspiele `release.yml` actions (`@v4` to current v7, SHA-pinned).

## Next steps / ideas
- Nothing open. To automate releases: create `LERNSPIELE_DISPATCH_TOKEN` (this repo) plus the lernspiele Actions secrets listed in its `docs/RELEASE.md`.

## 2026-11-07: relicensed to PolyForm Noncommercial 1.0.0
- Peter's order: only he may make money from the games. `LICENSE` is now the verbatim PolyForm Noncommercial 1.0.0 text with `Required Notice: Copyright 2026 Peter Aufner (https://prof.aufner.org)`; `package.json` license `PolyForm-Noncommercial-1.0.0`; content (learning-area texts, hints) CC BY-NC-SA 4.0; footers of all four pages, README and AGENTS.md updated. Versions before 2026-11-07 stay AGPL-3.0 for those who received them.
- Gates green (audit 0, tsc, 62 tests, build). Not released yet: the coordinator runs `npm run release` in lernspiele once for all games.

## 2026-11-15: web-modernize run (Modern Web Guidance legacy-scan)
- Scanned `src`, `tutorial`, `public` and the four HTML pages with `modern-web-guidance legacy-scan` (CLI 1.0.0; `dist`, `node_modules` left out). One finding: `dark-mode-toggle` on `public/theme-init.js:9`.
- Verified against the rubric: keepWhen matches, but the guide's remedy changes behaviour (system default instead of the fixed dark default, new toggle semantics, storage key shared with the lernspiele shell). Not applied; filed as a proposal in `.agents/to-do.md`.
- No code change, no release (dist unchanged). Report: `~/sync/ai/web-modernize/2026-11-15/sudoku-grove.md`.
- From now on the AGENTS.md "Web platform" rule is the standard for web work here.

## Open decisions (Peter, 2026-11-15)
- `.agents/to-do.md`: color scheme proposal (keep, half step, or full guide pattern together with lernspiele).
- Dependabot branch `origin/dependabot/npm_and_yarn/vite-8.3.7` is open (not touched by this run).

## 2026-12-12: ui-smells fixes merged and released (release agent R4, Peter: "Proceed with release of all ui changes for all projects")
- Merged `fix/ui-smells-2026-12-11` (5b54dec) into `main` as `f0c0787`; npm ci, audit 0, typecheck, 62 tests, build; CI green; pushed; fix branch deleted. Audit report: `~/code/ui-smells-alle-bestehenden-uis-gege/reports/sudoku-grove.md`.
- Released with `npm run release` in `~/code/lernspiele.aufner.org`: release `20261212042307-2610624`, 708 files match SHA-256, 33 game URLs and 1 redirect return HTTP 200, backup `~/lernspiele-backup-20261212042307-2610624.tar.gz`.
- Nothing open from the audit.
