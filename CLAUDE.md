# Dotfiles

Configs for Ghostty, Lazygit, Neovim and Starship, linked into place with symlinks:

- `ghostty/config.ghostty` -> `~/.config/ghostty/config.ghostty`
- `starship/starship.toml` -> `~/.config/starship.toml`
- `zsh/aliases.zsh` and `zsh/fzf.zsh` are not symlinked: `~/.zshrc` sources them directly from this repo
- `lazygit/config.yml` -> `~/Library/Application Support/lazygit/config.yml` (macOS) or `~/.config/lazygit/config.yml` (Linux)
- `nvim/` -> `~/.config/nvim`
- `ssh/config` -> `~/.ssh/config`: it includes `ssh/config.widetech` (work hosts) and `ssh/config.personal` (home hosts) from this repo

## Keep `shortcuts.md` up to date

Whenever you add, change or remove a keybinding in any of these configs (Ghostty `keybind`, Lazygit `keybinding`, Neovim keymaps or a plugin's `keys`), update `shortcuts.md` in the same change. Check the real bindings rather than relying on memory (`ghostty +list-keybinds`, `?` in Lazygit, `:map` in Neovim).

## Conventions

- Used on macOS and Linux (KDE): keep options for both (`macos-*` and `gtk-*` are each ignored on the other OS).

- Comments and `desc` fields in Neovim Lua files are written in English.
- The keyboard is Belgian AZERTY: avoid bindings that need `[`, `]`, `{`, `}` or digits without Shift.
- Do not run git commands (commit, push) unless asked.
