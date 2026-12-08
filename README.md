# Carrara Breeze

A dark Omarchy theme inspired by Carrara Software's desktop: charcoal surfaces,
violet accents, a black terminal and Moonfly's terminal/editor palette.

![Carrara Breeze on Omarchy](preview.png)

## Install

Requires Omarchy 4.5 or newer with the Omarchy shell.

```bash
omarchy theme install https://github.com/pedrohensto/omarchy-carrara-breeze-theme
```

Then select **Carrara Breeze** in the theme picker (`Super + Ctrl + T`), or run:

```bash
omarchy theme set "Carrara Breeze"
```

## Appearance

- Charcoal shell surfaces based on KDE Breeze Dark's Plasma 6.6.4 palette.
- A violet accent matched visually to Carrara's stream.
- A pure-black terminal with Moonfly's chromatic ANSI colors and brighter
  neutral text for reading code.
- Neovim, Helix, btop and other supported apps generated from `colors.toml`.
- On Omarchy 4.6, Papercraft and Arcade app icons use Carrara violet, lilac
  details and charcoal surfaces. Pick either set under **Appearance > Icons**.
- Qt window frames and floating titlebars use Breeze charcoal. Boot, login
  and shutdown use the same charcoal and violet as the lock screen.
- Two 3840×2400 orientations of the same geometric wallpaper. Run
  `omarchy theme bg next` to put the violet diagonal on the opposite side.

The theme uses Omarchy's normal Hyprland desktop. No KDE session, tiling script,
font, editor extension or executable hook is installed.

![Folio, Alacritty, Firefox, ChatGPT, Spotify and Steam in Papercraft (top) and Arcade (bottom)](docs/app-icons.png)

Both rows use the same Carrara Breeze palette. Omarchy 4.5 still reads
`icons.theme` to select Breeze Dark where `breeze-icons` is installed.

## Fidelity and local options

The preview shows Alacritty and Neovim in a real Omarchy session. Omarchy
generates the Aether colorscheme shown in the editor from this theme's
`colors.toml`. The window sizes and font sizes are local settings.

With Tree-sitter active, Aether shows function declarations in blue, strings
in green and numeric literals in orange. The neutral shades keep comments and
brackets visible against the black editor background. See
[Tree-sitter highlighting](docs/LOCAL-OPTIONS.md#tree-sitter-highlighting) to
check a token in your own buffer.

Carrara's own Neovim setup uses Moonfly with a transparent background and
CodeDark for lualine. For that editor setup, compact window gaps or terminal
translucency, see [Local options](docs/LOCAL-OPTIONS.md).

See [References](docs/REFERENCES.md) for the visual sources. The desktop
screenshot is from Omarchy 4.5.0-3. The icon preview was rendered with
Omarchy 4.6.0-1.

## Customize

Edit `colors.toml` for the terminal and editor palette. Its `icon_*` entries
control app icon details and its `splash_*` entries control boot and login
colors. The main icon gradient and the login logo both follow `accent`.
Edit `shell.toml` for shell surfaces, then reapply the theme. User terminal
font and padding preferences remain in the terminal's own configuration.

## Credits and license

- Carrara Software: visual inspiration and public Neovim configuration.
- KDE Breeze: desktop color references.
- [vim-moonfly-colors](https://github.com/bluz71/vim-moonfly-colors): ANSI and editor palette (MIT).
- Omarchy: shell template, theme generation, and the Papercraft and Arcade
  artwork shown in the icon preview (MIT).
- Wallpaper and theme integration: Pedro Henrique Santos Moreira.

MIT; see [LICENSE](LICENSE). This project is not affiliated with or endorsed by
Carrara Software, KDE or Omarchy.
