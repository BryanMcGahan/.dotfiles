# mise Tracking Migration Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** All dotfiles become real files tracked by mise, saved by the history watcher and synced to a private `dotfiles-history` repo with no manual commands.

**Architecture:** Replace each symlink into `~/.dotfiles` with a real copy, switch its `[dotfiles]` entry to `{ mode = "track" }`, install the `history-watch` service, connect a private origin in `sync` mode.

**Tech Stack:** mise 2026.12.3 (`mise dot`, `mise bootstrap services`), gh, git.

**Spec:** `~/.dotfiles/docs/2026-12-10-mise-tracking-design.md`

## Global Constraints

- Tracked paths: `~/.zshrc`, `~/.zprofile`, `~/.tmux.conf`, `~/.config/nvim`, `~/.config/ghostty`, `~/.bin`, `~/.config/mise`.
- Origin: private `BryanMcGahan/dotfiles-history`, HTTPS URL, `--sync sync`.
- `~/.dotfiles` stays untouched as the archive (except docs + the already-made nvim commit, pushed).
- Nothing is deleted; every replaced symlink's target still exists in `~/.dotfiles`.
- This is ops, not code: each task's "test" is a command whose output is compared to Expected.

## Review Focus

1. Git credential helper path breaks on a gh upgrade → background pushes fail silently (fixed in Task 1).
2. `~/.config/mise` replaced while mise is reading it → config not found (Task 2 copies first, swaps atomically with `mv`).
3. `.DS_Store` or other junk saved into history (Task 3 excludes).
4. Watcher LaunchAgent can't find `git`/credentials → saves or pushes fail (Task 4 verifies an end-to-end edit reaches GitHub).
5. A new machine can't restore from the repo (Task 4 dry-runs `mise bootstrap --adopt` into a temp HOME).

---

### Task 1: Credentials and archive push

- [ ] Point the git credential helper at mise's stable gh shim: `git config --global credential.https://github.com.helper` → `!<mise shims>/gh auth git-credential` (keep the empty reset entry before it).
  Expected: `git ls-remote https://github.com/BryanMcGahan/.dotfiles.git HEAD` succeeds.
- [ ] Commit the design + plan docs in `~/.dotfiles`, then `git push origin main` (includes cb79795).
  Expected: `git status -sb` shows `main...origin/main` with no "ahead".

### Task 2: Replace symlinks with real files and track them

- [ ] For each path, `~/.config/mise` first: copy the target to `<path>.new`, then `mv` the symlink aside to `<path>.symlink-old` and `mv <path>.new <path>`; remove the `.symlink-old` link (a link, not data).
  Expected: `[ -L <path> ]` false for all seven; `diff -r <path> <dotfiles target>` empty.
- [ ] In `~/.config/mise/config.toml`, change each `[dotfiles]` entry to `{ mode = "track" }` and add `"~/.config/mise" = { mode = "track" }`; update the header comment to the `--adopt` command.
  Expected: `mise dot paths` lists all seven; `mise dot status` reports no errors.
- [ ] `mise dot save`.
  Expected: `mise dot history` shows a checkpoint containing the seven paths.

### Task 3: Exclusions and watcher

- [ ] `mise dot exclude '**/.DS_Store'`.
  Expected: `mise dot files ~/.config/nvim` marks no `.DS_Store` as tracked.
- [ ] Add `[bootstrap.services.mise-history]` `builtin = "history-watch"` to `config.toml`; `mise bootstrap services apply`.
  Expected: `launchctl list | grep -i mise` shows the agent; `mise dot status` shows the watcher running.

### Task 4: Origin, end-to-end check, docs

- [ ] `gh repo create BryanMcGahan/dotfiles-history --private`; `mise dot origin set https://github.com/BryanMcGahan/dotfiles-history.git --sync sync`.
  Expected: first sync pushes; `gh api repos/BryanMcGahan/dotfiles-history/commits --jq length` ≥ 1; repo visibility PRIVATE.
- [ ] End-to-end: append a comment line to `~/.tmux.conf`, wait past debounce + sync interval, no manual commands.
  Expected: the line appears in the repo's latest `home/.tmux.conf`. Then remove the line (also syncs).
- [ ] New-machine dry run: `HOME=<tmp> mise bootstrap --adopt BryanMcGahan/dotfiles-history --dry-run` (if `--dry-run` is supported for adopt).
  Expected: lists the seven paths to restore, no errors.
- [ ] Update `~/.dotfiles/README.md` top section: archived; new-machine command is `mise bootstrap --adopt BryanMcGahan/dotfiles-history`. Commit + push the archive.
