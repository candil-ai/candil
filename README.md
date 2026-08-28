# Candil

**Make your know-how available.**

Candil turns your knowledge, methods and judgment into a capability that can work for others
— while you stay in control.

This repository holds the pre-launch landing page: a single static page, no build step,
no dependencies beyond Google Fonts.

## Structure

| Path | What it is |
| --- | --- |
| `index.html` | The landing page — header, hero, footer, one viewport. |
| `styles.css` | Global entry point (`@import` list for the tokens). |
| `tokens/` | Design tokens: fonts, colors, typography, spacing, effects. |

The visual identity (tokens, components, guidelines) is maintained in the
[Candil Design System](https://claude.ai/design/p/86d88c9b-faea-4e87-b770-08f0bba874ed)
project; `tokens/` and `styles.css` are verbatim copies from it, and `index.html` is the
static translation of its `ui_kits/landing` page.

## Run locally

Open `index.html` in a browser, or serve the directory:

```sh
python3 -m http.server 8000
```
