# Evergruv for Obsidian

An [Obsidian](https://obsidian.md) theme port of the
[evergruv](https://github.com/georglauterbach/evergruv) VS Code theme by
[Georg Lauterbach](https://github.com/georglauterbach) (MIT) — whose palette is
based on [Sainnhe Park's](https://github.com/sainnhe) **Everforest Light** and
**Gruvbox Material Dark**.

| | Dark variant | Light variant |
| --- | --- | --- |
| Base | Gruvbox Material | Everforest |
| Editor / chrome | `#1d2021` / `#141617` | `#f5f5f2` / `#ebebe4` |
| Accent | yellow `#d8a657` | green `#8da101` |
| Links & caret | blue `#7daea3` | blue `#3a94c5` |

Both variants live in this single theme; they switch with Obsidian's
**Theme appearance** setting (Dark / Light / Match system).

The color values are taken 1:1 from evergruv's theme definitions
(`reference/evergruv-dark.json`, `reference/evergruv-light.json`).

## Install

**Manual (any vault):**

1. Clone or copy this repository.
2. Copy `manifest.json` and `theme.css` into your vault's
   `.obsidian/themes/<any-name>/` folder (create it if missing).
3. In Obsidian: **Settings → Appearance → Theme** → pick the theme.
   Optionally **Check for updates** / re-copy the files after a release.

## How it's built

Obsidian 1.x derives almost the entire UI from a small primitive color layer,
so this theme only overrides the primitives plus a handful of semantic
variables where evergruv deliberately deviates:

- `--color-base-00 … --color-base-100` — neutral ramp (surfaces → text)
- `--color-red/orange/yellow/green/cyan/blue/purple/pink` — extended palette
  (drives callouts, canvas, graph, and syntax defaults)
- `--accent-h/s/l` — UI accent (buttons, toggles, checkboxes)
- `--code-*` — exact evergruv syntax token colors (edit **and** reading view)
- `--h1-color … --h6-color` — evergruv heading ramp
  (red → orange → yellow → green → blue → purple)
- Links + caret — evergruv blue, kept distinct from the accent
- Plus: code-block background, warm-tan selection, accent hover tint,
  yellow/green focus ring, modal borders, tinted scrollbars, tab text,
  blockquote background, indentation guides, callout colors

## Customize

Everything is grouped and commented in `theme.css`. The most useful knobs:

- `--color-base-*` — the neutral ramp (backgrounds, borders, text shades)
- `--color-red/orange/…` — the accent hues (syntax, callouts, canvas, graph)
- `--accent-h/s/l` — the UI accent
- `--code-*` — the exact syntax token colors
- `--h1-color … --h6-color` — markdown heading colors
- `--link-color`, `--caret-color` — link/caret blue

You can also override any of these from a CSS snippet without touching the
theme:

```css
/* .obsidian/snippets/my-tweak.css */
body {
  --h1-color: #d8a657;
}
```

## Thanks

This theme exists because of the original **evergruv** palette by
[Georg Lauterbach](https://github.com/georglauterbach) — thank you, Georg, for
sharing such a refined take on Gruvbox Material and Everforest, and for
documenting the colors so well that porting them was straightforward.

If you enjoy this port, the best ways to appreciate the original work:

- [Sponsor Georg on GitHub](https://github.com/sponsors/georglauterbach)
  (monthly or one-time)
- Star the [evergruv repo](https://github.com/georglauterbach/evergruv) or
  leave a [review on the VS Code Marketplace](https://marketplace.visualstudio.com/items?itemName=georglauterbach.evergruv)

evergruv itself builds on the work of [Sainnhe Park](https://github.com/sainnhe):
[Everforest](https://github.com/sainnhe/everforest) (light variant) and
[Gruvbox Material](https://github.com/sainnhe/gruvbox-material) (dark variant) —
he also accepts [sponsors](https://github.com/sponsors/sainnhe).

This Obsidian port is licensed under the MIT License; see [LICENSE](LICENSE).
