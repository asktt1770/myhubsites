# myhubsites

Local "hub" pages for pinned tabs in Brave. Each file is a single, self-contained
HTML page (no build step, no dependencies, no external requests) that lists the
sites I open often. Pin one per browser profile / container and use it as a
launchpad.

## Files

| File           | Account          | Theme  |
| -------------- | ---------------- | ------ |
| `job-hub.html` | Work account     | Green  |
| `pvt-hub.html` | Personal account | Purple |

## Usage

1. Open the HTML file in the browser profile / container you want it for.
2. Pin the tab so it stays put.
3. Click a card to open that site in a **new tab**. Links use `target="_blank"`
   and deliberately omit `rel="noopener"` so the new tab inherits the current
   container / profile.

## Editing

- **Add / change a link**: copy an `<a class="card">` block inside `.grid` and
  edit its `href`, the `.name` / `.sub` text, and the inline `<svg>` icon.
- **Change the theme colour**: edit the CSS custom properties in `:root` —
  `--accent` drives the accent, and `--bg` / `--panel` / `--line` / `--ink` /
  `--muted` set the surrounding palette. Gradients, hover states, and the header
  dot are built with `color-mix()` off `--accent`, so they follow automatically.

## Icons

Icons are inline SVGs from [simple-icons](https://simpleicons.org). Each `<svg>`
uses `fill="currentColor"`, and `.ico` sets `color: var(--accent)`, so every icon
renders as a single-colour glyph in the page's accent colour. Because the SVG
markup is embedded directly, the pages make no network requests and work offline.

## Note

Do not commit internal / company URLs (intranet hostnames, private tools) to this
public repository — leaking an internal hostname is a real risk. Keep such links
in a local-only copy.
