# College Radio

**College Radio is a music playlist converter and local-event discovery product** — built to make sharing music across platforms effortless, and to connect listeners to the live music happening around them.

## What it does

- **Music Playlist Converter** — convert playlists between **Apple Music and Spotify** with **one tap**, instead of rebuilding them track by track.
- **Playlist parsing backend** — a Python backend parses playlist data (tracks, ordering, and metadata) so a playlist can be matched and recreated on the other platform.
- **Mobile-first experience** — a React Native app puts conversion, sharing, and discovery in one place on the phone.
- **Local-event discovery & ticketing** — surface nearby live events and help listeners discover shows and get tickets, closing the loop from playlist to in-person music.

## Why

Playlists are how people share taste, but they are locked inside whichever streaming platform they were made on. College Radio removes that friction: one tap moves a playlist across platforms, and local-event discovery turns listening into going out.

## Competitive research

College Radio was shaped by competitive research into social music products including **Airbuds** and **AirbudFM** — studying how they handle listening activity, social sharing, and discovery, and where a playlist-first, event-connected product can do better.

## Traction & origin

College Radio grew out of live DJ and production work in **Beverly Hills** for my cousin **Amare**, where streams drew **~2,000 viewers per stream**. That audience — people who showed up live to hear what was playing — is the community College Radio is built for: discover music, convert and share playlists, and find the next local event.

## Tech stack

| Layer | Technology |
|---|---|
| Mobile app | React Native |
| Backend | Python (playlist parsing & conversion) |
| Web presence (this repo) | Next.js, React, TypeScript |
| Platforms | Apple Music API, Spotify API |

## This repository

This repo contains the College Radio web presence, built with Next.js and TypeScript.

### Run locally

```bash
npm install
npm run dev
```

Open [http://localhost:3000](http://localhost:3000) to view it in your browser.

### Scripts

```bash
npm run dev    # development server
npm run build  # production build
npm run start  # start production server
npm run lint   # lint
```

## Status

College Radio is a passion project currently on pause while I build [Phomin](https://github.com/kwabenagenfi) — and one I may return to.

---

Built by [Kobe Kwabena Genfi](https://github.com/kwabenagenfi) · [kwabehagenfi.com](https://kwabehagenfi.com)
