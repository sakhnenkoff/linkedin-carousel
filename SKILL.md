---
name: linkedin-carousel
description: Generate LinkedIn carousels with narrative development and theme support.
  Use when the user wants to create a LinkedIn carousel, slide deck for social media,
  or asks for /carousel. Two modes: "brainstorm" for guided narrative development,
  "generate" for direct content-to-carousel.
---

# LinkedIn Carousel Skill

## Routing

- `/carousel brainstorm` — read brainstorm-guide.md in this skill's directory, follow the interview flow
- `/carousel generate` — extract slides from conversation, confirm, generate
- `/carousel` (no subcommand) — ask which mode

## Slide Data Model

After brainstorming or extracting from conversation, structure slides as:

- **headline** (required): Bold text, rendered at weight 700
- **headline_secondary** (optional): Light-weight text on the next line, weight 300
- **body** (optional): Paragraph text below a thin rule line
- **emphasis** (optional): Inline-tag highlighted text (theme-specific treatment)
- **eyebrow** (optional): Small uppercase label above headline (e.g., "Layer 1")

Recommended slide count: 8-10 for LinkedIn engagement, but accept any count.

Confirm the slide breakdown with the user before generating. Present as a numbered list showing headline / body / emphasis per slide.

## Generation Process

1. List theme directories in this skill's `themes/` folder. Show each theme's `description.txt`. User picks one.
2. Read the chosen theme's `template.html` and `slide-fragment.html`.
3. Read block definitions from HTML comments at the top of `slide-fragment.html`:
   - Lines matching `<!-- BLOCK_NAME: <html content> -->` define how each optional block renders.
   - Read `<!-- THEME_EXPORT_BG: <color> -->` for the export background color.
4. For each slide in the data model:
   a. Start with the fragment HTML.
   b. Replace `{{SLIDE_NUM}}` with the zero-padded slide number (01, 02, ...).
   c. Replace `{{SLIDE_TOTAL}}` with total slide count.
   d. Replace `{{HEADLINE}}` with the headline text.
   e. Replace `{{HEADLINE_CLASS}}`: use `s-headline` if the slide has ONLY a headline (no body, emphasis, or eyebrow). Otherwise use `s-headline-md`.
   f. For each optional block (EYEBROW_BLOCK, HEADLINE_SECONDARY_BLOCK, BODY_BLOCK, EMPHASIS_BLOCK):
      - If the field has content: replace the block marker with the block definition HTML, then replace the inner value marker (e.g., `{{BODY}}`) with the content.
      - If the field is empty: remove the block marker entirely.
   g. Replace `{{AUTHOR_NAME}}` with the author name.
   h. Generate `{{PAGINATION_DOTS}}`: N dot divs with class `s-dot`, the current slide's dot gets class `s-dot active`.
5. Concatenate all generated slide HTML.
6. Read `template.html`. Replace:
   - `{{SLIDES}}` with concatenated slide HTML
   - `{{AUTHOR_NAME}}` with author name (globally)
   - `{{SLIDE_COUNT}}` and `{{SLIDE_TOTAL}}` with total count
   - `{{EXPORT_BG}}` with the value from the `<!-- THEME_EXPORT_BG: ... -->` comment in the slide fragment
7. Write result to `carousel/index.html` in the working directory.
   - If `carousel/` already exists, ask user whether to overwrite or choose a different directory.
8. Start `python3 -m http.server 8847` in the output directory (background). If port is in use, try 8848, 8849, etc.
9. Provide the preview URL to the user.

## After Generation

Tell the user:
- Click any slide in the grid to preview full-size (lightbox)
- Use arrow keys or buttons to navigate in lightbox
- Click "Export All" to download PNGs at 1080x1350
- The local server must be running for export to work

## Available Themes

List directories in this skill's `themes/` folder. Show each theme's `description.txt` (one line) during selection.

## Error Handling

- **Theme not found**: list available themes and ask user to pick again
- **carousel/ already exists**: ask user whether to overwrite or pick a different output directory
- **Port in use**: auto-increment port number (8847, 8848, 8849...)
- **CDN unreachable**: preview still works, export button will fail — inform user they need internet for PNG export
