# Technical Grid

A dark, warm-monochrome theme for [Omarchy](https://omarchy.org) — tan blueprint
line work on a near-black background, with sparse burnt-orange accents.

![Technical Grid](preview.png)

> **Requires Omarchy 4 (Quattro) or newer.** This theme ships no `.conf` files
> and targets the Lua-based Hyprland config only. It will not work on Omarchy 3
> or earlier.

## Install

```bash
omarchy theme install https://github.com/StefanMarAntonsson/omarchy-technical-grid-theme.git
omarchy theme set "Technical Grid"
```

## Palette

| Role | Colour |
| --- | --- |
| Background | `#161513` |
| Subtle grid | `#2F2A22` |
| Secondary lines | `#5F5345` |
| Primary lines / logo | `#857764` |
| Brighter line highlights | `#897B67` |
| Orange accents | `#AA471D` |

Body text is `#C4B5A0` (9.1:1 on the background). The six colours above are the
source palette; the ANSI hues are desaturated, warm-leaning derivations of them,
so syntax and `git diff` stay legible without breaking the monochrome look.

`#AA471D` is reserved for UI chrome — borders, badges, fills — where its 3.2:1
contrast is fine. Text that wants orange uses `#C96A2B` instead.

## What Omarchy themes automatically

Everything visual comes from `colors.toml`, which Omarchy renders through its
own templates in `$OMARCHY_PATH/default/themed/`. That covers the terminals
(Alacritty, Ghostty, Kitty, foot), Neovim, Hyprland borders, the Omarchy shell,
btop, Helix, Obsidian and more — no per-app config files needed.

`btop.theme` and `chromium.theme` are hand-tuned and ship directly.

Hyprland border colours are set in `colors.toml` via `hyprland_active_border`
and `hyprland_inactive_border`, because a theme installed from a git repo cannot
ship `hyprland.lua` — Omarchy drops any `*.lua` from a cloned theme.

## Manual extras

These two are real, hand-tuned themes that Omarchy does not install for you.

**Zed** — copy the theme into Zed's themes directory, then pick
`Technical Grid` from the theme selector:

```bash
mkdir -p ~/.config/zed/themes
cp technicalgrid.zed.json ~/.config/zed/themes/
```

**VS Code** — Omarchy generates its own VS Code theme from `colors.toml`, which
works out of the box. The bundled extension is a richer, hand-tuned variant. To
use it instead, symlink it into your extensions directory and reload:

```bash
ln -s "$PWD/vscode-extension" ~/.vscode/extensions/theme-technicalgrid
```

Then select `Technical Grid` from the colour theme picker.

## Background

The wallpaper lives in `backgrounds/`. Cycle backgrounds with
`omarchy theme bg next`.

## Licence

MIT — see [LICENSE](LICENSE).
