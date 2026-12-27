# Xbox 360 Blades for Diri

The original Xbox 360 dashboard (2005–2008) as a Diri skin.

![Diri with the Xbox 360 Blades skin](preview.png)

## Install

```sh
diri --plugin add cristicretu/diri-skin-xbox360
```

1. Allow it in Settings > Plugins.
2. Pick **Xbox 360 Blades** in Settings > Appearance > Skin.

The skin is two JSON files. It asks for no permissions and runs no code.

## Colors

The colors in `skin.json` were sampled from captures of the real dashboard.

| Part of Diri | Taken from |
| --- | --- |
| Header, selected row | The green Games blade, with its dark ink |
| Sidebar, code blocks, dialogs | The silver of the closed blades |
| Your messages, inline code | The white shine on a selected list row |
| Links and blue syntax | The X button |
| Purple, amber and red syntax | The System blade, the Guide, the B button |

Diri draws the window buttons and the progress bar with its own built-in colors.

Text is set in Trebuchet MS, because the dashboard's own font, Convection, isn't free to share.

## License

MIT. Not affiliated with Microsoft. Xbox and Xbox 360 are Microsoft trademarks.
