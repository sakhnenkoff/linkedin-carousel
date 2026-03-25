# LinkedIn Carousel

A Claude Code skill for generating LinkedIn carousels with narrative development and theme support.

![Preview — quiet-light theme](assets/preview-quiet-light.png)

## Installation

Clone this repo, then symlink to your Claude Code skills:

```bash
git clone https://github.com/sakhnenkoff/linkedin-carousel.git
ln -s /path/to/linkedin-carousel ~/.claude/skills/linkedin-carousel
```

## Usage

### Brainstorm mode

`/carousel brainstorm` — guided interview that develops your narrative arc, drafts slide copy, and generates the carousel. Asks four questions about your thesis, audience, and relationship to the content, then proposes narrative structures (reframe, layers, journey) before writing any slides.

### Generate mode

`/carousel generate` — describe your slides in natural language, the skill structures them, you confirm, pick a theme, and it generates the HTML.

### Just pick a mode

`/carousel` — asks which mode you want.

## Themes

| Theme | Preview | Description |
|-------|---------|-------------|
| `quiet-light` | White bg, black text | Clean, minimal. IBM Plex Sans + Mono. Black inline-tag emphasis. |
| `quiet-dark` | Dark bg, light text | Same system, inverted. Near-black background. White inline-tag emphasis. |

## What you get

The skill generates `carousel/index.html` in your working directory:

- **Grid preview** at 35% scale — see all slides at once
- **Click-to-lightbox** — click any slide to preview full-size, arrow keys to navigate
- **Export All** — downloads individual PNGs at 1080x1350 (LinkedIn's native carousel dimensions)
- **Export Current** — download just the slide you're looking at

Requires a local HTTP server for export (the skill starts one automatically).

## Slide data model

Each slide supports these fields:

| Field | Required | Description |
|-------|----------|-------------|
| `headline` | Yes | Bold text (weight 700) |
| `headline_secondary` | No | Light text on next line (weight 300) |
| `body` | No | Paragraph below a thin rule |
| `emphasis` | No | Inline-tag highlight (black bg, white text) |
| `eyebrow` | No | Small uppercase label above headline |

## Adding themes

Each theme is a self-contained directory in `themes/` with:

- `template.html` — full HTML shell (CSS, toolbar, lightbox, export JS) with `{{SLIDES}}` marker
- `slide-fragment.html` — single-slide markup with per-field markers
- `description.txt` — one-line description shown during theme selection

Copy an existing theme directory and modify freely. Themes have full control over markup, styling, and layout.
