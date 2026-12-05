# .dotfiles

macOS + Linux setup driven by [`mise bootstrap`](https://mise.jdx.dev/bootstrap.html).
Everything is declared in [`mise/.config/mise/config.toml`](mise/.config/mise/config.toml):
tools, OS packages, and dotfile symlinks.

## New machine

```sh
curl https://mise.run | sh
~/.local/bin/mise bootstrap --from https://github.com/BryanMcGahan/.dotfiles.git \
  --from-dir ~/.dotfiles --config-dir mise/.config/mise
```

This clones the repo to `~/.dotfiles`, links `~/.config/mise` to `mise/.config/mise`,
installs packages and tools, and symlinks the dotfiles. Add `--force-dotfiles` if
the machine already has a `~/.zshrc` etc. you want replaced.

## Day to day

- `mise bootstrap --update` — pull the repo and apply any changes
- `mi <tool>` (`mise use --global`) — add a tool; it's written straight into this repo
- `mise bootstrap packages use -g brew-cask:<app>` — add an OS package
