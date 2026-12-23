# Terminal tooling roadmap

Status tracker for "configure it like eza/tmux" work. When the user says
"continue working on it" (or asks for the next tool to configure), bring up
the lists below and pick the next item with them.

Last updated: 2026-12-23

## Configured and tracked in this repo (done)

- [x] zsh + oh-my-zsh + powerlevel10k — `.zshrc`, `.p10k.zsh`
      (prompt theme, tab title, dir jumper plugin `z`, autosuggestions, f-sy-h)
- [x] tmux — `.tmux.conf` (TPM, Catppuccin Mocha, resurrect/continuum, prefix C-Space, QOL keys, 10-char tab names, 1-based windows)
- [x] Atuin — `.config/atuin/config.toml` + Catppuccin Mocha theme
- [x] eza — `.config/eza/theme.yml` (bold sand-yellow folders `#E5C07B`, brand-colored language icons), aliases ls/ll/la/l/lt/lta/ld, zsh completion `.config/zsh/completions/_eza`
      - NOTE: LS_COLORS must stay unset (`DISABLE_LS_COLORS="true"` in .zshrc) or eza ignores the theme and shows blue folders
- [x] fsh — `.config/fsh/catppuccin-mocha.ini`
- [x] bat alias (`cat=batcat`), `.Xresources`, zutty desktop entry (`.local/share/applications`)

## Installed but still default / minimal (configure next)

- [ ] bat (batcat, /usr/bin/batcat) — only stock themes; alias `cat` already points to it
      Config: `~/.config/bat/config`; add Catppuccin Mocha `.tmTheme` into `~/.config/bat/themes` + `batcat cache --build`; style/italic/pager, `--map-syntax` for dotfiles
- [ ] btop (/usr/bin/btop) — `~/.config/btop/btop.conf` exists but uses `horizon.theme`, `vim_keys = False`, default presets
      Switch to Catppuccin Mocha theme file in `~/.config/btop/themes`, enable vim keys, tune presets/battery; then track `.config/btop` in dotfiles
- [ ] htop (/usr/bin/htop) — untouched default htoprc; tune or just use btop
- [ ] git (/usr/bin/git 2.43) — `.gitconfig` only has name/email
      Add: aliases (lg/st/undo/amend), pull.rebase, fetch.prune, rerere, merge.conflictStyle=zdiff3, diff.algorithm=histogram, core.pager=delta, global ignore; Catppuccin Mocha delta theme (needs git-delta)
- [ ] ripgrep (/usr/bin/rg) — no config
      Add `~/.ripgreprc` + `RIPGREP_CONFIG_PATH` in .zshrc: --smart-case, --hidden with .git excluded, Catppuccin colors, default excludes
- [ ] glow (/snap/bin/glow) — no config
      `~/.config/glow/glow.yml` with Catppuccin style + pager for markdown/README reading
- [ ] vim (/usr/bin/vim) — bare; either small `.vimrc` now (numbers, Catppuccin colorscheme, undo, clipboard) or separate Neovim project later
- [ ] zsh extras beyond eza — history options (HIST_IGNORE_SPACE, shared history), keybindings; oh-my-zsh plugins `colored-man-pages`, `extract`, `command-not-found`
      NOTE: `zsh-autocomplete` is installed in `~/.oh-my-zsh/custom/plugins` but NOT enabled; do not enable alongside zsh-autosuggestions (known conflict) — consider deleting the unused dir

## Not installed yet — candidates (no sudo needed: cargo or upstream binaries)

- [ ] delta (git-delta) — side-by-side diffs pager for git; Catppuccin theme
- [ ] fzf — Ctrl-T file picker, Alt-C fuzzy cd, previews with eza/bat; Atuin keeps Ctrl-R history
- [ ] fd (binary `fd`/`fdfind`) — friendlier find, pairs with fzf
- [ ] lazygit — TUI git (stage hunks, log, branches); pairs with delta
- [ ] yazi — modern terminal file manager with previews + Catppuccin flavor
- [ ] zoxide — smarter cd; optional (oh-my-zsh `z` plugin already jumps dirs)
- [ ] duf or gdu — pretty disk usage
- [ ] gh — GitHub CLI (PRs/issues — used to push this repo)
- [ ] direnv + just — per-project env vars / task shortcuts
- [ ] tealdeer (tldr) — example-based man pages
- [ ] fastfetch — Catppuccin system info card

## Suggested order

1. bat (quick win, matches eza)
2. btop Catppuccin Mocha (+ track in dotfiles)
3. git + delta (biggest daily dev payoff)
4. fzf + fd, then ripgrep config
5. lazygit and/or yazi when in the mood for something fun
6. vim/Neovim as its own project
