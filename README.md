# Quran Audio WebUI + Docker server

Self-hosted Quran audio streaming server for the Ayat Android TV add-on, plus a
Karbala-themed web player.

## What's here
- `web/index.html` — WebUI: Arabic RTL, surah list, ayat text display, search, audio player
- `web/manifest.json` — 6239 ayat entries (114 surahs), generated from the MP3 files on the server
- `web/texts.json` — full Quran text (Uthmani + simplified) keyed by `surah:file`
- `docker/` — nginx Dockerfile, docker-compose, Unraid template XML, and nginx config

## Deploy (Unraid)
1. Put the MP3s under `/mnt/user/media/ayatq/` (folders `0001/` … `0114/`, files `000.mp3`, `001.mp3`, …).
2. Copy `web/*` to `/mnt/user/media/ayatq/web/`.
3. Copy `docker/nginx.conf` to `/mnt/user/appdata/quran-audio/nginx.conf`.
4. Create the container from `docker/my-Quran-Audio-Server.xml` (Unraid → Docker → Templates).
5. Open **http://<unraid-ip>:8100/web/**.

## Audio URL template
`http://<host>:8100/ayatq/%04d/%03d.mp3` — e.g. `0001/001.mp3` (بِسْمِ اللَّهِ), `0001/000.mp3` (الاستعاذة).

## Notes
- Port 8080 is intentionally avoided (often used by other services); the container publishes 8100.
- nginx config enables HTTP Range (seek) and `audio/mpeg` MIME type.
- MP3 files are NOT committed — they are served from Unraid storage.
