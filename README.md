# Stream Player (Clappr + hls.js)

A dark-themed, single-file HTML video player supporting both iframe embeds and native HLS (`.m3u8`) playback via [Clappr](https://github.com/clappr/clappr) + [hls.js](https://github.com/video-dev/hls.js), with a quality/level selector, a lightweight on-page diagnostics panel, and placeholder ad-slot styling.

## Features
- Dual playback modes: iframe embed or HLS via Clappr/hls.js, chosen per-channel
- Quality/level selector plugin for adaptive bitrate streams
- Query-param driven channel routing (`?stream=<key>`)
- On-page diagnostics panel — surfaces JS errors, unhandled promise rejections, and library load status (handy for debugging on devices without console access, e.g. smart TVs / embedded browsers)
- Dark UI with a loading overlay, live indicator, and graceful "stream offline" fallback

## What's been removed from this public version
This file is stripped of everything specific to a live deployment:
- Real channel data (embed URLs, signed/DRM'd `.m3u8` manifests) — replaced with two example entries showing the expected shape
- Ad network keys and third-party ad scripts (popunder / social bar / banner slots) — replaced with empty placeholder containers
- Community/promo links — replaced with `YOUR_COMMUNITY_LINK_HERE` placeholders

## Usage
1. Populate the `channels` object in the `<script>` block with your own sources:
   ```js
   const channels = {
     "my-channel": { type: "video", name: "My Channel", url: "https://your-cdn.example.com/live/stream.m3u8" },
     "my-embed":   { type: "iframe", name: "My Embed", url: "https://example.com/embed/your-stream" }
   };
   ```
   In production, fetch this from your own backend/CMS rather than hardcoding it in the page.
2. Replace `YOUR_COMMUNITY_LINK_HERE` with your actual links, or remove the overlay/header block entirely.
3. Drop your ad network's script tag(s) into the `ad-slot-300x250` / `ad-slot-320x50` containers (or remove the ad zone if not needed).
4. Open `player.html?stream=my-channel` to test.

## Stack
- [Clappr](https://github.com/clappr/clappr) — player shell/UI
- [hls.js](https://github.com/video-dev/hls.js) — HLS playback engine
- [clappr-level-selector-plugin](https://github.com/clappr/clappr-level-selector-plugin) — quality switcher
- Vanilla JS, no build step required — single HTML file
