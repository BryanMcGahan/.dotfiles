# .dotfiles

> **Archived (2026-12-10).** Dotfiles are now tracked in place by mise and synced
> automatically to the private `BryanMcGahan/dotfiles-history` repo. Nothing here is
> linked anymore. New machine:
>
> ```sh
> curl https://mise.run | sh
> ~/.local/bin/mise bootstrap --adopt BryanMcGahan/dotfiles-history
> ```
>
> See `docs/2026-12-10-mise-tracking-design.md`. The rest of this README describes the old
> symlink setup.

macOS + Linux machine setup driven by [`mise bootstrap`](https://mise.jdx.dev/bootstrap.html).

One file, [`mise/.config/mise/config.toml`](mise/.config/mise/config.toml), declares everything:

| Section | What it does |
| --- | --- |
| `[tools]` | CLI tools and languages, installed by mise (same binaries on macOS and Linux) |
| `[bootstrap.packages]` | OS packages: Homebrew on macOS, apt/dnf/pacman on Linux |
| `[dotfiles]` | Symlinks from `~` into this repo |
| `[bootstrap.user]` | Login shell (zsh) |
| `[bootstrap.settings.macos.*]` | macOS preferences: Dock, Finder, keyboard, Dark mode, screenshots |
| `[tasks.bootstrap]` | Script run at the end of every bootstrap: installs apps that have no package (Herdr) |

On every machine `~/.config/mise` is a **symlink to `mise/.config/mise` in this repo**, so
anything that edits the global mise config (`mise use -g`, etc.) edits this repo directly.

```
.dotfiles/
├── mise/.config/mise/config.toml   ← the bootstrap config (~/.config/mise links here)
├── zsh/.zshrc, zsh/.zprofile       → ~/.zshrc, ~/.zprofile
├── tmux/.tmux.conf                 → ~/.tmux.conf
├── nvim/.config/nvim/              → ~/.config/nvim
├── ghostty/.config/ghostty/        → ~/.config/ghostty
└── bin/.bin/                       → ~/.bin   (on PATH; holds `tmx`)
```

---

## Set up a new machine

### 1. Prerequisites

**macOS**

```sh
xcode-select --install     # git + compilers
/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"
```

**Linux** (Ubuntu/Debian, Fedora, or Arch): you need `curl`, `git`, and `sudo` (mise uses
`sudo` to install packages with apt/dnf/pacman). Homebrew is not needed.

### 2. Install mise and bootstrap

```sh
curl https://mise.run | sh
~/.local/bin/mise bootstrap --from https://github.com/BryanMcGahan/.dotfiles.git \
  --from-dir ~/.dotfiles --config-dir mise/.config/mise
```

This:

1. clones this repo to `~/.dotfiles`
2. links `~/.config/mise` → `~/.dotfiles/mise/.config/mise`
3. installs OS packages, symlinks the dotfiles, applies macOS settings, sets zsh as the login shell
4. installs every tool in `[tools]`
5. runs `[tasks.bootstrap]`, which installs the Herdr desktop app if it's missing

**Machine already has a `~/.zshrc` (or other dotfiles)?** Bootstrap refuses to overwrite
them. Back them up, then re-run with `--force-dotfiles`:

```sh
mkdir -p ~/.dotfiles-backup && cp -p ~/.zshrc ~/.zprofile ~/.dotfiles-backup/ 2>/dev/null
~/.local/bin/mise bootstrap --yes --force-dotfiles
```

**`~/.config/mise` already exists?** The link can only be created if it's missing or empty.
Move it aside first: `mv ~/.config/mise ~/.config/mise.bak`.

Preview first if you want to see what would happen: add `--dry-run`.

### 3. Finish up

- Open a new terminal so `.zshrc` and `.zprofile` load.
- macOS: log out and back in so the keyboard and Dock settings take effect everywhere.
- `gh auth login` to sign in to GitHub (needed for pushing changes back).
- Launch `nvim` once; it asks to install its plugins (vim.pack), and Mason installs the language tools.

---

## Day to day

### The loop

1. Change something (commands below, or edit `config.toml` by hand).
2. Apply it on this machine: `mise bootstrap` (or a narrower command shown below).
3. Commit and push from `~/.dotfiles`.
4. On your other machines: `mise bootstrap --update`, which pulls the repo and applies it.

Bootstrap only changes what differs from the config, so it's always safe to re-run.

### Check what's going on

```sh
mise bootstrap status        # every part: installed / applied / missing
mise bootstrap --dry-run     # what a run would change
mise dot status              # just the dotfiles
```

### Add a tool (CLI or language)

Prefer `[tools]` over OS packages for CLI tools: mise installs them the same way on
macOS and Linux.

```sh
mi jq@latest            # mi = mise use --global
```

Use `@latest` to keep the entry as `"latest"`; without it mise pins the exact version it
resolved (e.g. `jq = "1.8.2"`). Find the tool's name with `mise search <name>` or
`mise registry <name>`.

Remove one: `mise unuse -g jq`.

Update everything to the newest versions: `mise upgrade`, or `mise bootstrap --upgrade`
to also upgrade OS packages.

### Add an OS package or Mac app

Use these for things mise can't install as a tool: GUI apps, system daemons, shells.

```sh
mise bootstrap packages use -g brew-cask:firefox     # Mac app
mise bootstrap packages use -g brew:wget             # Homebrew formula
```

Then open `config.toml` and **add the OS condition**, since the command doesn't add one.
Otherwise Linux machines will try (and fail) to install a cask:

```toml
[bootstrap.packages]
"brew-cask:firefox" = { os = "macos" }
```

Packages that exist on both platforms under different managers:

```toml
tmux = { os = "linux" }                 # unprefixed: apt / dnf / pacman, whichever the distro has
"brew:tmux" = { os = "macos" }
openssl = { os = "linux", names = { apt = "libssl-dev", dnf = "openssl-devel" } }
```

Third-party Homebrew taps just work by name, e.g. `"brew:owner/tap/formula"`.

To remove a package, delete its line. Mise won't uninstall it. To clean up, preview with
`mise bootstrap packages prune --dry-run`. **Careful:** prune also removes Homebrew
formulae you installed by hand outside this config.

### Add an app that only has an install script

Some apps (like the Herdr desktop app) have no Homebrew/apt package, only a
`curl ... | sh` installer. Add them to `[tasks.bootstrap]` in `config.toml`.

That task runs at the end of **every** `mise bootstrap`, so guard each installer with
an "already installed?" check, or it reinstalls every time:

```toml
[tasks.bootstrap]
run = '''
if [ ! -e "$HOME/Applications/Herdr.app" ] && [ ! -e "${XDG_DATA_HOME:-$HOME/.local/share}/herdr-app" ]; then
  curl -fsSL https://releases.herdr.dev/app/install.sh | sh
fi
'''
```

Read a script before adding it: it runs on every machine you bootstrap. Test it with
`mise bootstrap --only task`.

### Add a dotfile

Pick a folder in the repo for it (one folder per app, as with the rest), then:

```sh
mise dot add ~/.gitconfig --source ~/.dotfiles/git/.gitconfig
```

This moves the file into the repo, adds a `[dotfiles]` entry, and replaces the original
with a symlink. **Always pass `--source`**, otherwise the file lands at the top level of
`~/.dotfiles` instead of its own folder.

For a directory, or to write the entry by hand:

```toml
[dotfiles]
"~/.config/lazygit" = { source = "~/.dotfiles/lazygit/.config/lazygit" }
```

then `mise dot apply`.

Keep sources as `~/.dotfiles/...` (not `/Users/...`) so the same entry works on Linux, where
home is `/home/...`.

### Edit an existing dotfile

Just edit it. `~/.zshrc`, `~/.config/nvim/...` etc. are symlinks, so you're editing the repo.
Commit and push.

### Stop managing a dotfile

Delete its line from `[dotfiles]`, then remove the symlink and put a real file back:

```sh
rm ~/.foo && cp ~/.dotfiles/foo/.foo ~/.foo
```

### Change macOS settings

They live in the `macOS settings` part of `config.toml`:

- `[bootstrap.settings.macos.dock]`, `.finder`, `.keyboard`, `.trackpad`: named settings
  ([list of keys](https://mise.jdx.dev/bootstrap/macos-defaults.html))
- `[bootstrap.settings.macos.defaults]`: anything else, as raw `defaults write` values:

  ```toml
  "com.apple.screencapture" = { "disable-shadow" = true }   # domain = { key = value }
  ```

Apply and restart the apps that cache their settings:

```sh
mise bootstrap macos defaults apply      # add --dry-run to preview
killall Dock Finder SystemUIServer       # keyboard changes need a log out
mise bootstrap macos defaults status     # anything that drifted shows "differs"
```

**Finding a setting's key:** run `defaults read > /tmp/before`, change it in System
Settings, run `defaults read > /tmp/after`, then `diff /tmp/before /tmp/after`.

Gotchas:

- Values are written literally: `~` and `{{ env.HOME }}` are **not** expanded. Anything
  that needs your home path (like the screenshot folder) goes in `[tasks.bootstrap]` as a
  `defaults write` with `$HOME`.
- Match the type macOS stores. If status keeps showing `differs (real; expected integer)`,
  write the value as a float (e.g. `tilesize = 17.0`).
- The Dock `apps` list replaces the whole Dock. Only list apps every Mac will have.

### macOS-only or Linux-only shell config

Guard it in `.zshrc`:

```sh
[[ $OSTYPE == darwin* ]] && alias love="/Applications/love.app/Contents/MacOS/love"
[[ $OSTYPE == linux* ]]  && alias open="xdg-open"
```

---

## Notes

- **Linux** is configured but hasn't been tested on a real machine yet. Expect the first
  run to need small fixes.
- **macOS-only:** Ghostty and Bitwarden are installed only on macOS.
- **Update mise itself:** `mise self-update`, or `mise bootstrap --self-update`.
- Full docs: [bootstrap](https://mise.jdx.dev/bootstrap.html),
  [packages](https://mise.jdx.dev/bootstrap/packages/),
  [dotfiles](https://mise.jdx.dev/dotfiles.html).
