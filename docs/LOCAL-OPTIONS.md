# Optional local appearance

These options are not applied by installing the theme. Omarchy regenerates
terminal configuration and Lua from `colors.toml` for repository-installed themes.

## Tree-sitter highlighting

With Aether and the Python parser active, place the cursor on a token and run
`:Inspect`. In `def total(qtd: float):`, the declaration keyword is violet
(`@keyword.function`), the function name is blue (`@function`), and the
parameter is cyan (`@variable.parameter`). Other languages can assign different
captures. An attached language server can also supply a semantic token at the
same position. `:Inspect` shows both layers.

If the Tree-sitter section is missing, check the file type with `:set filetype?`.
In an editor using nvim-treesitter, install the matching parser (for example,
`:TSInstall python`), reopen the file and use `:InspectTree` to view the parse
tree. Markdown code fences with a language label also need that language's
parser to highlight the embedded code.

Aether's comments have 7.84:1 contrast on black and 4.93:1 on its highlighted
cursor line. Brackets have 4.69:1 on black and 2.95:1 on that line. If you
prefer the black background on every code line, `:set cursorlineopt=number`
keeps the cursor-line emphasis in the line-number column.

## Exact Moonfly and CodeDark in Neovim

For the same editor colorscheme as Carrara, configure your existing Neovim
plugin manager with `bluz71/vim-moonfly-colors`, set
`vim.g.moonflyItalics = false` and `vim.g.moonflyTransparent = true` before
loading `moonfly`, and select `codedark` in lualine.

These settings apply across themes if you enable them in your personal editor
configuration. See the [Moonfly setup guide](https://github.com/bluz71/vim-moonfly-colors#installation)
for plugin manager instructions.

## Compact Hyprland geometry

Optional Omarchy 4.5 Lua settings for `~/.config/hypr/looknfeel.lua`:

```lua
hl.config({
  general = { gaps_in = 3, gaps_out = 6, border_size = 1 },
  decoration = { rounding = 2 },
})
```

These values are an Omarchy adaptation, not exported Kröhnkite settings. Keep
your preferred layout and keybindings.

## Light terminal translucency

For a hint of wallpaper behind the terminal, set its background opacity to
90%. Text stays fully opaque. With Moonfly's transparent background enabled,
the wallpaper also shows through the editor.

Set the relevant option in your terminal's personal configuration:

| Terminal | Setting |
| --- | --- |
| Ghostty | `background-opacity = 0.90` |
| Alacritty | `opacity = 0.90` under `[window]` |
| Kitty | `background_opacity 0.90` |
| Foot | `alpha=0.90` under `[colors-dark]` |

These are optional personal settings, not automatically installed by the theme.
On a handwritten local theme, they can instead live in its terminal configuration
overrides; repository-installed themes regenerate those files from the palette.
