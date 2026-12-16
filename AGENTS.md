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

- **Don't reinvent the wheel.** Check other branches, old PRs and issues, and upstream projects first. If a working implementation exists, port it instead of writing a second, weaker one. Always give attribution and links for anything borrowed, and verify license compatibility.
- **Read the documentation** for the APIs, formats, and tools you touch (Qt/PySide6, Win32, packaging) before implementing.
- **Search the web for existing implementations.** When you hit a problem, check whether someone else has already solved it, and draw inspiration and precedent from similar open-source projects.
- **Prefer an existing library** over a custom implementation when it fits. **Ask first** before adding a dependency; propose it rather than silently adding one.

## Code conventions

- **No type hints.** The owner prefers plain old-school Python. Clarity, simple names, and docstrings over annotations. (The codebase is read by humans, not type-checked.)
- Comments explain **why**, not what. If a comment would just restate the code, rewrite the code to be clearer instead. Never delete or omit comments while editing.
- Line length 79 (PEP8), enforced by ruff.
- Pythonic and simple. Write code a reader can follow without mental gymnastics; favor the clear, straightforward approach over clever one-liners and premature optimization.
- Architecture: the pixel→value calibration math must stay **Qt-free** (importable without PySide6) so it stays unit-testable and portable. Everything else (overlay, calibration UI, tray, hotkeys) is ordinary Qt code. No artificial core/shell package split beyond that.

## Code changes

- **Keep diffs minimal and readable.** Reviewers should see only the changes the task requires. Don't move, rename, reorder, or reformat unrelated code, tests, comments, or documentation. If a move or rename is genuinely needed, do it in its own commit and explain why. Don't mix behavior changes with refactoring or renaming: combining them makes the diff unreadable.
- **Inspect the staged diff before committing.** Check `git diff --cached --stat` and the full diff for deleted tests, comments, moved blocks, and formatting-only changes. Every deletion or move must be intentional and called out in the commit message; formatting-only changes should not be mixed with behavior changes.
- **Don't delete, reword, or reformat comments, TODOs, or docs that are still accurate.** Comments explain *why* — intent, edge cases, trade-offs — not *what*. If a comment only restates the code, make the code clearer instead. Historical context that explains current behavior is worth keeping. Keep the author's wording while it remains accurate; edit only what the change makes wrong. Wording-only changes are churn.
- **Don't rewrite or replace test files wholesale.** Keep existing test names and docstrings; update expectations minimally and append regression cases. Delete a test only when its behavior is demonstrably obsolete, and explain the deletion in the commit message.
- **Always write or update unit tests** when changing code. New functions get tests; bug fixes get regression tests.
- **Verify behavior by running it**, not by reading the diff. When a change is hard to test, say so and give a manual command or example. Run `pytest` before pushing.
- **Update all affected documentation** in the same change: README, code comments/docstrings, and any guides the change affects. Update this AGENTS.md when the development guidelines change. If the project has translated READMEs, update them too when a change affects the English README.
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

## Writing commit messages and PR descriptions

Write for someone who has never opened the files, has no access to the conversation that produced the change, and will read this months later. The diff shows *what* changed; the message must supply the model of the system in which the change makes sense.

1. **Lead with the change.** One sentence: what changed and where. Then explain it properly.
2. **State the old behaviour as a spec.** What did the code assume, and what actually happens at runtime? Do not assume the reader can reconstruct it from function names or from the new code.
3. **Describe mechanisms, not verdicts.** Replace "flaky", "racy", "wrong" and "broken" with the sequence of events that produces the failure, quoting real input and output where possible. A label says something is bad; a mechanism says why.
4. **Explain how the old behaviour could look fine.** Where a false positive is possible, say what the passing case was actually measuring. That is usually the central insight, and it is the part a future reader cannot recover from the diff.
5. **Make the causal chain explicit and ordered.** Because A, B had no value; because B was absent, C could only guess. Use concrete nouns instead of "this" or "it" when the referent was a sentence or two back.
6. **Separate what changed from what deliberately did not.** Name the non-goal, and say where displaced responsibility or coverage now lives ("we no longer check X here; X is covered in Y"), so the next reader does not assume a gap.
7. **Keep it self-contained.** Describe the problem in words before citing issue or PR numbers, define terms on first use, and do not rely on the reader having followed the history. Links are supporting evidence, never the explanation: if understanding the change requires opening another issue or PR, the message is incomplete.
8. **Use prose for reasoning, bullets for parallel facts.** Complete sentences, one idea each. Length is not the constraint; clarity is. Chopping prose into Simple English does not make it clearer.

If you had to ask questions to understand your own change, those questions and their answers belong in the message.

**Template:**

```
<one sentence: what changed, and where>
<background: how the thing behaves today, in terms a newcomer can follow>
<problem: the concrete failure, with real evidence, and why it could look fine>
<change: what now happens, what deliberately does not, and where that moved>
```

## PRs and issues

- **Always open a PR for your work; use a topic branch, not `master`.** All changes must be submitted as PRs so they can be revised independently. This applies to every agent, including cloud agents in ephemeral sandboxes: never finish a task without opening a PR, since the sandbox filesystem is lost when the session ends. Do not merge or close PRs or issues, and do not delete branches that would close PRs; leave a comment with your recommended action and let the maintainer handle it.
- **Rework an existing PR in place.** Back up the head branch before a force-push (`git push origin <head-branch>:backup/<head-branch>` and confirm the backup ref exists), then force-push with `--force-with-lease`. If anything goes wrong, restore from the backup.
- **Rebase on the default branch** when editing an existing remote branch, so it runs against the latest test suite and the merge history is less messy.
- **Prefer small, reviewable PRs.** Each PR should have one scope; split unrelated fixes into separate PRs and cross-link related PRs and issues. For stacked PRs, list the merge order and what each commit does so reviewers can read commit-by-commit.
- **Don't expand a PR's scope** because a reviewer mentioned an out-of-scope issue; fix that separately and rebase on top.
- **Address automated review comments (e.g. CodeRabbit) before flagging the PR for human review.** Verify each finding against the current code before acting — some comments are stale (superseded by a later push) or out of scope (fix those in their own PR). When a thread is addressed, resolve it with an explanatory reply stating why, not silently. Each round only surfaces new or still-unresolved findings; CodeRabbit's Autofix checkboxes and Prompt-for-AI blocks are optional conveniences.
- **Docstring wording and architecture changes are their own repo-wide PR.** Changing existing docstring text, docstring conventions, or the repository's structure/pipeline is not a follow-up to tack onto an unrelated PR; open a separate PR that applies the change consistently across the whole repository, not just the files the current PR touches.
- PR description: **Background** (what should work), **Problem** (what is wrong), **Visible symptoms**, **What this changes** (scope and non-goals), **Why you might not want to merge this**, **Tests**, **Related work** (when stacked PRs or merge order matter). It should stand alone for a reviewer who has not read the issue or agent chat.
- **Say why the user might not want to merge it.** Every PR description must include a plain-English **Why you might not want to merge this** section, written for the person deciding whether to merge rather than for someone auditing the diff. State the tradeoffs the change accepts (a new dependency, a behavior or public-API change, extra latency, migration cost, new failure modes), what it deliberately does not handle, and any simpler or alternative ways to get the same result that were considered and why they were not chosen. If there is genuinely no meaningful downside, say so in one line rather than leaving the section out. This is the case against taking the change, not a restatement of it.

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
- [ ] PR references any related issue with `Fixes #`
