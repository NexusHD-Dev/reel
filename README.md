# reel.

A single-file movie and TV browser built on TMDB, with playback through the vidfast embed.

**Live site:** <https://roblesraje1-design.github.io/reel/>

![Reel home](screenshot.png)

## Features

- **Live TMDB data** — trending, in theatres, popular, top rated, on the air, plus search with debounced results.
- **Detail pages** — synopsis, runtime, genres, top cast with photos, official trailer in a modal player, and Rotten Tomatoes Tomatometer + Popcornmeter scores.
- **Player** — vidfast embed with theme sync, season/episode picker and next-episode support.
- **Settings** — six accent themes (Crimson, Lime, Ice, Violet, Amber, Mono), start page, autoplay, reduce motion and watch-history clearing. Preferences persist in localStorage.
- **No build step** — one `index.html`, no dependencies, no bundler.

## Run

Open `index.html` directly, or serve the folder:

```bash
python -m http.server 8080
```

Then visit <http://localhost:8080>.

## Notes

- The TMDB API key is **embedded in `index.html`** for personal use. Rotate it before publishing this repository publicly.
- Rotten Tomatoes scores are read best-effort from public RT pages through `r.jina.ai` and cached in localStorage for 14 days; titles without an RT page simply show no badge.
- Playback is provided by the third-party [vidfast](https://vidfast.vc) service. This project hosts no video and is not affiliated with TMDB, Rotten Tomatoes or vidfast. Use it for personal experimentation only.

## License

No license is included; all rights reserved by the author.
