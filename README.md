# myhubsites

A local "hub" page for pinned tabs in Brave — a launchpad grid of the sites I open
often. One file, `hub.html`, drives every account/container; which one it shows is
chosen by a `?hub=` query parameter. Meant to be opened on a PC.

## Usage

Pin one tab per browser profile / account, each pointing at `hub.html` with its
`?hub=` key:

```
file:///…/hub.html?hub=job    # work account  — green,  "J"
file:///…/hub.html?hub=pvt    # personal      — purple, "P"
```

Click a card to open that site in a **new tab**. Links use `target="_blank"` and
deliberately omit `rel="noopener"` so the new tab inherits the current profile /
container.

Both hubs render the **exact same card grid** — same apps, same order — so
[Vimium](https://vimium.github.io/) link hints stay stable across accounts and the
muscle memory carries over. Only the account signals differ per hub: the theme
colour, the tab favicon (J / P), the header label, and the footer.

## Adding a hub or an app

Everything lives in the two arrays at the top of the `<script>` in `hub.html`; there
is **no build step**.

- **New account/container** → add one entry to `HUBS` and pin `hub.html?hub=<key>`:
  ```js
  side: { title: "side", letter: "S", label: "side hub",
          accentDark: "#f59e0b", accentLight: "#b45309", favText: "#1a1206",
          footer: "…" },
  ```
  The whole palette is derived from the two `accent` colours via `color-mix()`, so
  no CSS changes are needed.
- **New app** → add one entry to `APPS` (shared by every hub, so the order — and
  therefore the Vimium hints — stays in sync automatically):
  ```js
  { name: "Figma", url: "https://www.figma.com/" },              // icon: faviconV2 of the url
  { name: "Gmail", url: "https://mail.google.com/mail/u/0/", icon: gs("gmail") },   // pinned logo
  { name: "Maps",  url: "https://www.google.com/maps/", fav: "https://maps.google.com/" }, // faviconV2 of a different URL
  ```

## Icons

Icons are fetched from **external services at page load** (URLs only, built in JS —
nothing embedded, so there is no per-icon upkeep). Each `<img>` has an `onerror`
fallback to a second service. Resolution order per app:

- `icon:` — an explicit image URL (used for Google Workspace logos via `gs()` and for
  the [simple-icons](https://simpleicons.org) CDN via `si()`), else
- `fav:` — a **canonical URL** fed to Google's **faviconV2** endpoint (for apps whose
  real favicon lives at a different URL than the card links to, e.g. Maps), else
- the default: **faviconV2** of the card's own URL. It takes the full URL, so it is
  path-aware and even tells `docs.google.com/document` from `/spreadsheets` apart.

Trade-off vs. an embedded version: the page makes network requests for icons (it is
**not** offline), in exchange for zero icon maintenance. A couple of apps with no
distinct source (Contacts, Vids) fall back to the generic Google "G". The `.ico`
tile is white so full-colour and dark logos stay legible on either theme.

## Colour & theme

Each hub's palette is derived from a single accent colour (one for dark mode, one for
light) via `color-mix()`, and follows the OS light/dark setting through
`prefers-color-scheme`. App labels are shown in the accent colour so the account is
obvious at a glance. The accent is applied before first paint to avoid a flash.

## Unknown / missing hub (fail-loud)

`?hub=` only controls the **look**; the real account is whichever profile the tab is
pinned in. So a mistyped or missing `?hub=` must never silently masquerade as a real
hub. When the key is absent or unknown, `hub.html` renders a **neutral grey picker**
("select a hub" / "unknown hub: …") listing the valid hubs in their own colours,
rather than defaulting to one — a typo is caught immediately instead of showing the
wrong account's colours.

## Note

Do not commit internal / company URLs (intranet hostnames, private tools) to this
public repository — leaking an internal hostname is a real risk. Keep such links in a
local-only copy.
