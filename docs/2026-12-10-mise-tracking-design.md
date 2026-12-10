# Dotfiles fully managed by mise (track mode) — design

Date: 2026-12-10 · Size: small change

## Why
Tracking should be as thoughtless as possible: edit a file and it is saved and synced to the
other machines without running git commands.

## Goals
- Every dotfile is a real file in place, tracked by mise (`mode = "track"`).
- Edits are saved automatically (history watcher) and pushed/pulled automatically (`history.sync = "sync"`).
- A new machine is one command: `mise bootstrap --adopt <repo>`.

## Non-goals / anti-goals
- Not keeping the symlink-into-`~/.dotfiles` layout alongside tracking (two histories of the same files).
- Failure even if it works: secrets ending up in the synced history; edits silently not syncing
  because credentials are missing; losing the current files during the migration.

## Approaches considered
- **A. mise track mode + private origin repo with auto sync (chosen):** most hands-off.
- B. Keep symlinks + `~/.dotfiles` git repo, add mise tasks for commit/push/pull: readable repo,
  but syncing still needs a manual step.
- C. Track `~/.dotfiles` itself while keeping symlinks: not described by mise's docs; two histories.

## Design
- **Tracked paths:** `~/.zshrc`, `~/.zprofile`, `~/.tmux.conf`, `~/.config/nvim`, `~/.config/ghostty`,
  `~/.bin`, `~/.config/mise` (whole folder; `*.local.toml` files are never saved by mise).
- **Migration (per path):** replace the symlink with a real copy of its target, then change its
  `[dotfiles]` entry from `{ source = ... }` to `{ mode = "track" }`. `~/.config/mise` goes first,
  since mise reads its config through that link.
- **Watcher:** `[bootstrap.services.mise-history]` with `builtin = "history-watch"`, installed with
  `mise bootstrap services apply` (macOS LaunchAgent).
- **Origin:** a new private GitHub repo `dotfiles-history`, connected with
  `mise dot origin set <url> --sync sync`. Stored in `config.local.toml` (per machine).
- **Credentials:** `gh auth login` + `gh auth setup-git` (git credential helper), so the watcher can push.
- **Exclusions:** `.DS_Store`.
- **Docs:** update the comments at the top of `config.toml` and the `~/.dotfiles` README to say the
  new-machine command is `mise bootstrap --adopt BryanMcGahan/dotfiles-history`.
- **`~/.dotfiles`:** kept untouched as an archive (and the pending nvim commit pushed), not deleted.

## Safety
- Back up all seven targets before the migration (`~/.dotfiles` is itself the backup, unchanged).
- Secret scan before connecting the origin (done: none found); mise also scans before each push.
- Verify after: `mise dot status` clean, an edit to a tracked file shows up in the origin without
  any manual command.

## Left to the builder
Exact order of commands, the `mise dot exclude` glob, wording of the doc updates.
