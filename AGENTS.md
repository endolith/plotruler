# PlotRuler

PlotRuler is a **cross-platform** desktop overlay for reading (X, Y) values off a graph shown on screen. Calibrate once against a known plot (click two points per axis, type their values), then hover to read coordinates and click to copy.

The graph itself is **never rendered by PlotRuler** — it is whatever other app is on screen underneath the overlay (a browser, a PDF viewer, a plotting window). PlotRuler is a **live translucent overlay** that sits on top and reads through it, not a screenshot/frozen-image workflow. Calibration persists to disk across sessions and across hide/show.

Stack: Python 3.14 (conda env `plotruler`) · PySide6 6.11.2 (Qt) · pytest. The app is tray-resident; **Win+Alt+P** toggles the overlay.

These rules apply to anyone — human or agent — changing the code.

## Quick commands

```sh
conda activate plotruler
python -m plotruler        # run the app
pytest                     # run tests
ruff check .               # lint
ruff format .              # auto-format
python build/build.py      # build dist/PlotRuler.exe (requires pyinstaller)
```

## Environment

- Work only in the conda env `plotruler` (Python 3.14). Never touch the system Python.
- Dependencies and tool config live in **`pyproject.toml`** (PEP 621, hatchling build backend). No `requirements.txt`.
- Windows is the primary platform, but the app is meant to be **cross-platform and useful to other people**. Keep the math and calibration model platform-agnostic; the overlay/tray/hotkey shell is Windows-first and may use small Win32 shims where needed.

## Before writing code

- **Don't reinvent the wheel.** Check other branches, old PRs and issues, and upstream projects first. If a working implementation exists, port it instead of writing a second, weaker one. Attribute borrowed code and check its license.
- **Read the documentation** for the APIs, formats, and tools you touch (Qt/PySide6, Win32, packaging) before implementing.
- **Prefer an existing library** over a custom implementation when it fits. **Ask first** before adding a dependency; propose it rather than silently adding one.

## Code conventions

- **No type hints.** The owner prefers plain old-school Python. Clarity, simple names, and docstrings over annotations. (The codebase is read by humans, not type-checked.)
- Comments explain **why**, not what. If a comment would just restate the code, rewrite the code to be clearer instead. Never delete or omit comments while editing.
- Line length 79 (PEP8), enforced by ruff.
- Pythonic and simple. Write code a reader can follow without mental gymnastics; favor the clear, straightforward approach over clever one-liners and premature optimization.
- Architecture: the pixel→value calibration math must stay **Qt-free** (importable without PySide6) so it stays unit-testable and portable. Everything else (overlay, calibration UI, tray, hotkeys) is ordinary Qt code. No artificial core/shell package split beyond that.

## Code changes

- **Keep diffs minimal and readable.** Reviewers should see only the changes the task requires. Don't move, rename, reorder, or reformat unrelated code, tests, comments, or documentation. If a move or rename is genuinely needed, do it in its own commit and explain why. Don't mix behavior changes with refactoring or renaming: combining them makes the diff unreadable.
- **Don't delete, reword, or reformat comments, TODOs, or docs that are still accurate.** Comments explain *why* — intent, edge cases, trade-offs — not *what*. If a comment only restates the code, make the code clearer instead. Historical context that explains current behavior is worth keeping.
- **Don't rewrite or replace test files wholesale.** Keep existing test names and docstrings; update expectations minimally and append regression cases.
- **Always write or update unit tests** when changing code. New functions get tests; bug fixes get regression tests.
- **Verify behavior by running it**, not by reading the diff. When a change is hard to test, say so and give a manual command or example. Run `pytest` before pushing.
- **Update all affected documentation** in the same change: README, code comments/docstrings, and any guides the change affects. Update this AGENTS.md when the development guidelines change.
- **Don't hand-edit generated artifacts.**
- **Never commit credentials, secrets, or agent-generated scratch files** (summary notes, chat dumps, session logs).

## GUI conventions

- One frameless translucent window. Title bar, crosshair, readout, and instruction box are custom-painted with QPainter — there are no native widgets.
- Calibration is stored in **absolute screen coordinates** (physical pixels). Moving or resizing the overlay never invalidates a calibration.
- DPI-aware: Qt high-DPI scaling is on, and the math must stay correct at 100% and 150% display scaling. This silently corrupting values would be the worst failure mode.

## Testing

- pytest covers the math (`tests/test_*.py`). Every test function needs a docstring stating what behavior it verifies and why. New functions get tests; bug fixes get regression tests.
- The GUI is **not unit-tested** — translucent always-on-top overlays are interaction- heavy and don't test well without a running event loop. Keep widgets thin (logic in testable functions), and verify the GUI by running it. pytest-qt can be added later if a real need shows up.
- Give testing instructions to the user *before* running the program.

## Hotkey

- **Win+Alt+P** is the default summon/toggle hotkey (P for PlotRuler). It is configurable — this is required, not optional. It is unclaimed on stock Windows; the only known collision is PowerToys' optional "Mouse Pointer Crosshairs", and Win+Ctrl+P is a free alternative if that matters. Avoid plain Ctrl+Alt+Space — Visual Studio and ReSharper both bind it, so IDE users would have to remap.
- **Ctrl+N** (new calibration) and **Esc** (hide) are in-app keys, not global.

## Commits

- Conventional Commits: `feat:`, `fix:`, `test:`, `refactor:`, `docs:`, `chore:`.
- Small, atomic commits: one coherent idea plus its tests and docs — nothing else. History should read as if each commit was correct the first time.
- **Fold follow-up fixes into the commit that caused them** (`git rebase -i` with `fixup`) instead of stacking "fix" commits.
- Comprehensive messages: subject summarizes; body explains the problem, the approach, and any trade-offs. Avoid meta-commentary about the commit process.
- Reference related issues (`Fixes #N`, `Partially addresses #N`).
- The human is the author; the agent is co-author (`Co-authored-by:` trailer naming the agent, e.g. `Co-authored-by: opencode <opencode@anomalyco.ai>`).
- Never commit agent-generated scratch files (summary notes, session dumps, chat exports). If one is accidentally committed in an unmerged branch, remove it from history with `git rebase -i` rather than adding a "delete file" commit that leaves an add-then-delete pair.

## PRs and issues

- **Open a PR for every change; use a topic branch, not `master`.** Do not merge or close PRs or issues; leave that to the maintainer.
- **Rework an existing PR in place.** Back up the head branch before a force-push (`git push origin <head-branch>:backup/<head-branch>` and confirm the backup ref exists), then force-push with `--force-with-lease`. If anything goes wrong, restore from the backup.
- **Prefer small, reviewable PRs.** Each PR should have one scope; split unrelated fixes into separate PRs and cross-link related PRs and issues.
- **Don't expand a PR's scope** because a reviewer mentioned an out-of-scope issue; fix that separately and rebase on top.
- Address automated review comments (e.g. CodeRabbit) before flagging the PR for human review.
- PR description: **Background** (what should work), **Problem** (what is wrong), **Visible symptoms**, **What this changes** (scope and non-goals), **Tests**, **Related work** (when stacked PRs or merge order matter). It should stand alone for a reviewer who has not read the issue or agent chat.

## Versioning

- **Semantic Versioning** (MAJOR.MINOR.PATCH). Bump MAJOR on breaking changes, MINOR on new features, PATCH on fixes; pre-release tags (`-rc1`, etc.) are allowed when preparing a release.
- The version lives in **three places** that must be bumped together in the same commit:
  - `pyproject.toml` → `[project] version`
  - `plotruler/__init__.py` → `__version__`
  - `build/version_info.txt` → the `filevers`/`prodvers` tuples and the `FileVersion`/`ProductVersion` strings
- Docstring on the entry point or README may mention the version, but only as a mirror of these three.
- The version in the code is the source of truth; tag a release with a matching `vX.Y.Z` when cutting one.

## Docs

- Update the README when user-visible behavior changes.
- Update this AGENTS.md when the development guidelines change.

## Scope (current)

MVP is: live translucent overlay; linear-rectangle calibration only (X axis then Y axis, two click-points each); hover-to-read; click-to-copy with "copied" confirmation; custom always-visible translucent title bar with resize handles; calibration + window position persistence; tray icon and global hotkey.

Deferred: corner/homography mode, log axes, X-only/Y-only modes, pins/slope readout, CSV digitizing.

`spec.md` is the product reference. When it conflicts with decisions recorded here, this file wins — the spec was AI-written and worded more rigidly than the product actually is.

## Done checklist

- [ ] `pytest` passes locally
- [ ] `ruff check .` passes
- [ ] Behavior verified by running the app or tests (or a clear reason it can't be)
- [ ] New logic has tests with docstrings
- [ ] Affected docs updated (README, AGENTS.md)
- [ ] No credentials, secrets, or scratch files in the diff
- [ ] Commits are atomic and their messages explain why
