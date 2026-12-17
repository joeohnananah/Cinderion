# Cinderion

**Auto-clipper for YouTube.** Paste a link, scan the transcript, pull the strongest moments, render vertical 9:16 clips with burned-in captions.

[![Live](https://img.shields.io/badge/live-joeohnananah.github.io/Cinderion-ff3b5c?style=flat-square)](https://joeohnananah.github.io/Cinderion/)
![Version](https://img.shields.io/badge/version-5.1--beta-ff3b5c?style=flat-square)
![Stack](https://img.shields.io/badge/stack-FastAPI%20·%20ffmpeg%20·%20yt--dlp-e8e2d6?style=flat-square)

---

## What it does

Cinderion turns long-form YouTube videos into ready-to-post vertical clips:

- **Transcript scan** — pulls captions remotely, no full video download
- **Moment scoring** — hook words, punctuation energy, numbers, pace, keywords
- **Vertical layout** — 9:16 render with blurred background fill
- **Burned-in captions** — header, caption, style, position, size
- **Real MP4 export** — ffmpeg trims the range, applies speed, encodes
- **Real SRT export** — timed transcript lines for the selected range
- **Real waveform + frames** — audio peaks and 6 thumbnails per clip
- **Batch scan** — paste multiple URLs, score candidates

All processing runs on the backend. The site is a static glass UI on GitHub Pages.

---

## Two modes

**Simple** — just the essentials: paste link → Find → pick clip → Render MP4. Quick presets (15s / 30s / 60s), auto-pick best, caption style chips, copy caption.

**Advanced** — full clipper control: Finder tuning, Editor trim/crop/speed, Media overlays + SFX, Stats, **Deck** with live meters, FPS readout, and lens/grid controls (radius, trail, cell size, alpha, glow, lens mode), plus batch queue.

---

## Quick start (local)

### Backend

```bash
pip install fastapi uvicorn youtube-transcript-api yt-dlp
# ffmpeg must be on PATH
ffmpeg -version

uvicorn backend:app --host 0.0.0.0 --port 8000
