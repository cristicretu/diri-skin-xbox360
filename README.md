# Xbox 360 Blades for Diri

The original Xbox 360 dashboard (2005–2008) as a Diri skin.

![Diri with the Xbox 360 Blades skin](preview.png)

- The window is the green Games blade, held between silver ones.
- The tabs on the left are your projects. Click one to open its newest session.
- The selected session has the dashboard's sweep of light, and the rail opens around it.
- The window buttons are the B, Y and A buttons. Point at them to see the letters.
- Terminals, notes, diffs and web pages sit in a framed page.

## Install

```sh
diri --plugin add cristicretu/diri-skin-xbox360
```

1. Allow it in Settings > Plugins.
2. Pick **Xbox 360 Blades** in Settings > Appearance > Skin.

Version 2 needs a Diri with the Blades material. An older Diri says it doesn't know the material `blades` and keeps the skin it had. For an older Diri, use [version 1](https://github.com/cristicretu/diri-skin-xbox360/tree/v1.0.0).

The skin is JSON and two font files. It asks for no permissions and runs no code.

## Colors

The colors in `skin.json` were sampled from captures of the real dashboard.

| Part of Diri | Taken from |
| --- | --- |
| Window, header, footer | The Games blade |
| Blades at the sides | The silver of the closed blades |
| Selected row, your messages, code | The light on a selected list row |
| Links and blue syntax | The X button |
| Purple, amber and red syntax | The System blade, the Guide, the B button |

## Font

The dashboard's own font, Convection, isn't free to share. If it is installed on your Mac, the skin uses it. Otherwise text is set in [Monda](https://fonts.google.com/specimen/Monda), which comes with the skin under the SIL Open Font License (`fonts/OFL.txt`).

## License

MIT, except Monda. Not affiliated with Microsoft. Xbox and Xbox 360 are Microsoft trademarks.
