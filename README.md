# Helix

A customizable Obsidian theme in sapphire blue and orange, with light and dark modes.

![Preview](res/Helix.gif)

## <img src="res/Helix.png" width=30> Highlights

- **Three colors drive everything.** Set `--hx-primary`, `--hx-accent` and `--hx-background`; headings, greys, code, callouts and the rest derive from them.
- **Sapphire headings.** H1 to H6 step in tone toward the text colour (darker in light mode, lighter in dark mode).
- **Orange accent** for italics, link underlines, checkbox frames and the active-tab cap.
- **Light and dark** follow Obsidian's *Base color scheme* (including *Adapt to system*).
- **Three fonts.** Primary (*Inter* sans) for text, secondary (serif) for the Properties panel and file-type labels, mono (*Source Code Pro*) for code, frontmatter and the status bar.
- **∞ horizontal rules**, with a plain-line option.
- **Extra task states:** `- [/]` in progress, `- [-]` cancelled, `- [!]` important.

<details>
<summary><strong>Screenshots…</strong></summary><br>

![](res/2026-12-11_09-30-20.png)
![](res/2026-12-11_09-30-45.png)
![](res/2026-12-11_09-31-23.png)
![](res/2026-12-11_09-32-28.png)
![](res/2026-12-11_09-32-50.png)
![](res/2026-12-11_09-33-08.png)
![](res/2026-12-11_09-33-49.png)
![](res/2026-12-11_09-35-18.png)
</details>

## <img src="res/Helix.png" width=30> Install

1. Download [`theme.css`](https://github.com/erykjj/helix/releases/latest/download/theme.css) and [`manifest.json`](https://github.com/erykjj/helix/releases/latest/download/manifest.json).
2. Put both in `<your vault>/.obsidian/themes/Helix/`.
3. In Obsidian[^1]: **Settings → Appearance → Themes → Helix**.

## <img src="res/Helix.png" width=30> Customise

**With the [Style Settings](https://github.com/obsidian-community/obsidian-style-settings) plugin**: pick the three base colours separately for light and dark, or switch to a plain horizontal rule.

**Without it:** edit the variables at the top of `theme.css`, in the palette block:

```css
--hx-primary:    #1b7cc4;  /* dark mode: #6cb1ef */
--hx-accent:     #e86f00;
--hx-background: #fafafa;  /* dark mode: #1e1e1e */
```

Dark-mode values live in the `body.theme-dark` block just below.

## <img src="res/Helix.png" width=30> Notes

- Obsidian's *Accent color* setting is ignored; the accent comes from `--hx-accent`.
- *Settings → Appearance → Font* still overrides the primary and mono fonts.
- The eight `--color-*-rgb` triplets can't be derived by CSS. If you change the primary or accent, update them by hand to match.

## <img src="res/Helix.png" width=30> Credits

Based in part on [*Vortex*](https://github.com/abhimangs/Obsidian-Vortex) by Abhiman Sundararajan.

[![Static Badge](https://img.shields.io/badge/releases-orange?logo=rss&logoColor=orange&color=black)](https://github.com/erykjj/helix/releases.atom)

[^1]: Requires Obsidian 1.13 or later