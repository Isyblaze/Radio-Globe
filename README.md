# Radio Globe

Spin a night-time globe of live radio stations from around the world. Tap a glowing dot to listen, then tune west or east through nearby stations with a burst of radio static in between.

**Live demo:** https://radio-globe.ostrav-online.workers.dev

![Radio Globe on a phone: a night-time globe of live stations, playing Yaren FM from Türkiye](screenshot.jpg)

## Features

- 3D globe with up to 1,800 live stations, colored by genre
- Tap a dot to tune in, with tuning static until the stream connects
- Tune west and east through the 40 nearest stations
- Genre filters, plus search by station, country or tag
- Country browse that loads up to 150 more stations for a country
- Random station, favorites (stored on your device) and shareable station links
- Lock-screen controls (Media Session API) and installable on a phone as an app

## How it works

A static site with no backend and no API keys.

- **Globe:** globe.gl (three.js)
- **Stations:** the public Radio Browser directory, called straight from the browser. Stations are filtered to ones that play in a browser: valid coordinates, passing the directory's health check, HTTPS MP3/AAC only.
- **Audio:** one audio element connects directly to each broadcaster. Nothing is proxied or recorded.
- **Hosting:** Cloudflare, deployed from this repo.

## Run locally

```
python3 -m http.server 8080 --directory public
```

Then open http://localhost:8080.

## Roadmap

- Cluster dots when zoomed out for smoother phones
- Replace the globe textures with NASA imagery
- Part of a family of small browser products built from open geospatial data; next up is a satellite pass tracker

## License and credits

Code: [MIT](LICENSE). Third-party code, data and images are listed in [CREDITS.md](CREDITS.md).
