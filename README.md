# IconForge — Cold-Tone SVG Icon Generator

A professional icon generator with a cold-tone European/American aesthetic.
Generates SVG icons across 6 categories, with a balanced mix of standard
functional icons and creative abstract designs.

## Quick Start

Open `index.html` in any modern browser. No build step, no dependencies.

## Features

- **6 Icon Categories** — Navigation, Actions, Communication, Objects, Technology, Abstract
- **115 Icons** — 57 standard + 58 creative (~50/50 split)
- **Cold-Tone Palette** — Blues, teals, cool purples, muted slates
- **European/American Aesthetic** — Clean geometric lines, minimalist sophistication
- **Filter & Search** — Checkbox categories, type chips (All / Standard / Creative), live search
- **Multi-Select** — Click icons to select, Ctrl+A to select all shown
- **SVG Export** — Download selected icons as individual `.svg` files
  - Uses File System Access API to let you choose save folder (Chrome/Edge)
  - Falls back to sequential browser downloads in other browsers
- **Customizable Export** — Set file prefix for organization

## Usage

1. **Browse** icons in the grid
2. **Filter** by category checkboxes in the sidebar
3. **Toggle** between All / Standard / Creative type chips
4. **Search** for specific icons by name
5. **Click** icons to select them (or use Select All)
6. **Export** selected icons via the Export button
7. **Choose** a save folder and file name prefix

## Icon Categories

| Category      | Standard | Creative | Description                          |
|---------------|----------|----------|--------------------------------------|
| Navigation    | 12       | 4        | Arrows, home, menu, links, globe     |
| Actions       | 16       | 5        | CRUD, media controls, tools          |
| Communication | 4        | 3        | Mail, chat, bell, phone, network     |
| Objects       | 19       | 7        | UI elements, media, commerce         |
| Technology    | 6        | 5        | WiFi, cloud, database, code          |
| Abstract      | 0        | 17       | Pure creative geometric compositions |

## Design Philosophy

- **Cold tones only** — blues (#5b7fff), teals (#3db8b0), purples (#7c5ce7), ice (#8ecae6)
- **Stroke-based** — clean 2px strokes with rounded caps/joins
- **24×24 viewBox** — standard icon grid for compatibility
- **Creative icons** — geometric abstractions, negative space, tessellations, orbital forms, architectural references

## Browser Support

All modern browsers (Chrome, Firefox, Edge, Safari).
Best export experience in Chromium browsers (File System Access API).

## License

MIT
