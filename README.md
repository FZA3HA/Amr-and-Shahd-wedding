# Amro & Shuhad — Wedding Invitation

A static single-page wedding invitation site, inspired by
https://ahmed-and-aya-wedding.vercel.app/, customized for Amro & Shuhad.

## Files
- `index.html` — the whole site (HTML + CSS + JS, self-contained).

## Preview locally
Open `index.html` in any browser, or serve the folder:
```
python -m http.server 8099
```
then visit http://localhost:8099

## Deploy to Vercel
1. Create a new project on Vercel and import this folder (or drag-and-drop).
2. No build step needed — it's a static site.

## Customize
- Names, date, time, venue, address, map link: edit the text in `index.html`.
- Countdown target date: change `var T=new Date('2026-03-13T20:00:00+03:00')` (use your timezone offset).
- Photos: replace the placeholder SVG data-URIs (`data:image/svg+xml;base64,...`) with your own image data-URIs or file paths.
- Guestbook: disabled by default (credentials cleared) so it never writes to the original site's database. To enable, create your own Supabase project and fill `U` and `K` in the script.

## Notes
- Fonts fall back to system fonts (Georgia / cursive) since the original custom fonts are not embedded.
- Floating hearts/butterflies and tap hearts are included.
- Guestbook messages are stored in Supabase table `guestbook` with columns `name`, `message`, `created_at`.
