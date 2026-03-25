# LinkedIn Carousel

A Claude Code skill for generating LinkedIn carousels with narrative development and theme support.

## Installation

Clone this repo, then symlink to your Claude Code skills:

```bash
ln -s /path/to/linkedin-carousel ~/.claude/skills/linkedin-carousel
```

## Usage

- `/carousel brainstorm` — guided interview to develop narrative, then generate
- `/carousel generate` — describe your slides, pick a theme, generate
- `/carousel` — choose a mode

## Themes

| Theme | Description |
|-------|-------------|
| quiet-light | Clean white, IBM Plex Sans, minimal. Black inline-tag emphasis. |
| quiet-dark | Same system, inverted. Near-black background. |

## Output

Generates `carousel/index.html` in your working directory. Open via local HTTP server, click "Export All" for 1080x1350 PNGs.
