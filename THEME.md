# Changing the theme

Current theme: **Catppuccin Mocha** (Starship-style prompt layout).

All theme files below live in `~/dotfiles` and are symlinked into `~` (`.p10k.zsh`, `.tmux.conf`, `.Xresources`, `.config/fsh/catppuccin-mocha.ini`, `.config/eza/theme.yml`, `.local/share/applications/zutty.desktop`). Edit the files in `~/dotfiles`, then reload the relevant tool.

## 1. Prompt colours (Powerlevel10k)

File: `~/dotfiles/.p10k.zsh` (symlinked as `~/.p10k.zsh`), section:

    # =========================[ Theme: Catppuccin Mocha ]=========================

At the top of that section there are role colours:

    P10K_CRUST     # text on coloured blocks
    P10K_RED       # OS icon block
    P10K_PEACH     # username@host block
    P10K_MAUVE     # directory block
    P10K_YELLOW    # git branch/status block
    P10K_GREEN     # detected language/framework block
    P10K_SAPPHIRE  # conda block
    P10K_LAVENDER  # time + command duration block

Edit the hex values there, save, then in your shell:

    source ~/.zshrc

Everything on the prompt bar reads from those variables; no other prompt colours need editing.
Extra accents (`P10K_TEAL`, `P10K_SKY`, `P10K_BLUE`, `P10K_BASE`, ...) live right below and are used by optional segments.
Dividers: segments sit directly against each other with clean straight color-block edges (no separator glyph, so no extra lines); the prompt start/end caps stay round (`` / ``).

To switch to another Catppuccin flavour, replace those values with the flavour's palette (for example Frappé:
base `#303446`, crust `#232634`, red `#e78284`, peach `#ef9f76`, yellow `#e5c890`, green `#a6d189`, sapphire `#85c1dc`, lavender `#babbf1`).

## 2. Command-line syntax highlighting (fast-syntax-highlighting)

Files: `~/.config/fsh/<theme>.ini` (currently `catppuccin-mocha.ini`).
Switch with:

    fast-theme XDG:catppuccin-mocha

## 3. tmux colours

File: `~/.tmux.conf`, block `# Catppuccin Mocha theme`.
Edit the hex values there and reload with:

    tmux source-file ~/.tmux.conf

## 4. Zutty terminal palette

- `~/.Xresources` — 16 ANSI colours + cursor colour (`zutty.color0..15`, `zutty.cursorColor`).
- `~/.local/share/applications/zutty.desktop` — launches `/usr/bin/zutty` with `-bg/-fg/-cr`.
- After editing `~/.Xresources`: `xrdb -merge ~/.Xresources` (on X11).

## 5. eza (`ls`) colours

`~/.config/eza/theme.yml` is a symlink to a theme in `~/repos/eza-themes/themes/`.
Point it at another file there, e.g.:

    ln -sfn ~/repos/eza-themes/themes/catppuccin-mocha.yml ~/.config/eza/theme.yml
