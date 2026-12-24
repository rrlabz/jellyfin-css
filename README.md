# jellyfin-css

A Netflix-inspired dark theme for Jellyfin (Modern layout), built in pure CSS (`Theme/Jellyfin.css`) with multi-device support for Desktop, Laptop, Tablet, Mobile, and TV (`layout-tv` / WebView client apps).

## Installation

1. Open your Jellyfin **Dashboard** → **General** → **Custom CSS**.
2. Paste the following at the top of the **Custom CSS** field:

```css
@import url("https://cdn.jsdelivr.net/gh/rrlabz/jellyfin-css@v1.2.0/Theme/Jellyfin.css");
```

*(Use `@main` instead of `@v1.2.0` if you always want the latest commit, though pinning a release tag is recommended for production.)*

3. Click **Save** and hard-refresh your browser (`Cmd + Shift + R` / `Ctrl + F5`).

> **Note:** `@import` requires this repository to be **public**. If you prefer not to use an external CDN, you can copy and paste the contents of `Theme/Jellyfin.css` directly into **Custom CSS** or self-host `Theme/Jellyfin.css` behind your reverse proxy.

### Updating & Releases
- **Pinned releases**: Push a `v*` tag (see [Creating a Release](#creating-a-release-tagging)) to automatically create a GitHub Release with `Theme/Jellyfin.css` attached, then update the version in your `@import` URL.
- **If using `@main`**: jsDelivr caches `@main` for several hours. After pushing changes, you can purge the cache at:
```
https://purge.jsdelivr.net/gh/rrlabz/jellyfin-css@main/Theme/Jellyfin.css
```

## Creating a Release (Tagging)

Pushing any tag matching `v*` triggers `.github/workflows/release.yml` to create a GitHub Release with auto-generated notes and `Theme/Jellyfin.css` attached:

```bash
git pull origin main
git add -A
git commit -m "Release v1.2.0"
git push origin main
git tag v1.2.0
git push origin v1.2.0
```

## Features

- **Netflix Palette & Typography**: `#141414` background, `#181818` surfaces, `#e50914` accents, `Inter` + `Bebas Neue` with native OS font fallbacks.
- **Header & Navigation**: Transparent gradient header at top, solid `#141414` on scroll, `JELLYFIN` wordmark, and clean text-only nav links.
- **Cards & Rows**: Smooth hover zoom with inward `transform-origin` on edge cards, red progress bars, and clean `My Media` thumbnails.
- **Detail Views**: Full-bleed backdrop fade, clearlogo positioning, solid white **Play/Resume** button, circular action discs, and clean metadata/episode lists.
- **Multi-Device**: Responsive fluid gutters (`clamp(16px, 4vw, 64px)`), `100dvh` hero sizing, touch-friendly targets, safe-area insets for mobile WebViews, and `.layout-tv` D-pad focus rings.
- **Plugin Support**: Pre-styled for **Media Bar** and **KefinTweaks** if installed.


## Optional: Remove Refresh White Flash
Jellyfin Web loads Custom CSS asynchronously after React boots. If you use a reverse proxy (Nginx/Caddy), you can inject the dark background into `index.html`'s `<head>` so the first paint is `#141414`:

```html
<style>html,body{background:#141414!important;color-scheme:dark;}</style>
```
