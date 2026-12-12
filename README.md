# World TV

A responsive browser-based global IPTV directory and player.

## Features
- Browse public M3U channel lists by country.
- Search channels and filter by category.
- HLS playback through hls.js where supported; native playback for other stream types.
- Import a local M3U/M3U8 playlist or load a playlist URL.
- Save favourites locally in the browser.
- Responsive layout for desktop and mobile.

## Run
Open `index.html` in a modern browser, or publish the repository with GitHub Pages.

## Channel data and usage
Country playlists and the global playlist are provided by the community-maintained [iptv-org/iptv](https://github.com/iptv-org/iptv) project. Stream availability, rights, and regional restrictions vary by channel and jurisdiction. Use only streams you are authorized to access. This project does not host or redistribute video streams.

## Notes
- Some streams block browser playback, require a supported codec, use geo-restrictions, or may be offline.
- HTTPS hosting is recommended. Some browsers restrict media playback from local files.
- The player cannot bypass DRM, authentication, geo-blocking, or broadcaster restrictions.
