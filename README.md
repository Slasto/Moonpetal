# Moonpetal

> This theme and its CSS files were generated with the assistance of AI.

An Obsidian theme with a dark and a light mode. Dark mode puts pastel colors on a near-black background; light mode uses darker shades of the same hues on a warm, paper-like off-white. The palette is adapted from [Catppuccin](https://github.com/catppuccin/catppuccin).

It is lightweight and minimal: a single CSS file of about 16 KB that mostly changes colors and leaves Obsidian's layout as it is.

## Screenshots

### Dark

![Headings, text styles and links in dark mode](./img/dark/1.webp)

![Callout, table, code blocks and tags in dark mode](./img/dark/2.webp)

### Light

> Note: I'm not fully happy with the light mode yet, so it may change in future versions.

![Headings, text styles and links in light mode](./img/light/1.webp)

![Callout, table, code blocks and tags in light mode](./img/light/2.webp)

## What it does

- **Keeps text readable in both modes.** Body text, headings, emphasis, links and syntax colors have a contrast ratio of at least 4.5:1 (WCAG AA for normal text) against the note and code block backgrounds. Neither mode uses pure black or pure white as the background.
- **Makes emphasis easy to spot.** Italic, bold and bold italic each have their own tint, on top of the change in font style.
- **Shows heading levels at a glance.** H1 to H6 go from red through orange, yellow, green and teal to blue.
- **Tells file types apart in the file explorer.** Folders, notes, images, audio, video, canvases and bases get their own icons, and PDFs are marked in red. (Icons are embedded in the CSS)
- **Colors callouts by type**, so a warning doesn't look like a tip.

## Fonts

Moonpetal uses [Inter](https://rsms.me/inter/) for text and [JetBrains Mono](https://www.jetbrains.com/lp/mono/) for code. The fonts are not bundled: if they aren't available, Obsidian's defaults are used.

## Installation

### From Obsidian (recommended)

Open the [theme page](https://community.obsidian.md/themes/moonpetal), or:

1. Go to **Settings > Appearance > Themes > Manage**.
2. Search for **Moonpetal**.
3. Click **Install and use**.

### Manual

1. Create the folder `your_vault/.obsidian/themes/Moonpetal/`.
2. Copy `theme.css` and `manifest.json` into it.
3. Select **Moonpetal** in **Settings > Appearance**.

### As a CSS snippet

1. Copy `theme.css` into `your_vault/.obsidian/snippets/`.
2. Enable it in **Settings > Appearance > CSS snippets**.

## Credits and license

Colors adapted from Catppuccin (MIT License). The theme and its CSS were created with the help of AI.

Distributed under the MIT License. See `LICENSE` for details.