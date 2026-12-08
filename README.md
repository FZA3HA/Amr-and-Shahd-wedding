# Amr & Shahd — Wedding Invitation

A static single-page wedding invitation site, customized for Amr & Shahd.

## Live
- **Published**: https://fza3ha.github.io/Amr-and-Shahd-wedding/
- **Repo**: https://github.com/FZA3HA/Amr-and-Shahd-wedding

## Files
- `index.html` — the whole site (HTML + CSS + JS).
- `images/` — `hero.png`, `moment1.png`, `moment2.png`, `moment3.png`.
- `vercel.json` — optional Vercel config.
- Deployable to any static host (GitHub Pages, Vercel, Netlify, ...).

## Preview locally (optional)
Open `index.html` in any browser, or serve the folder locally (since the page uses relative `images/`):
```
python -m http.server
```
then visit http://localhost:8000

## Deploy
### GitHub Pages
1. Push the repo to GitHub.
2. Settings → Pages → Source: branch `main`, folder `/ (root)` → Save.
3. Site at `https://<user>.github.io/<repo>/`.

### Vercel / Netlify
- Import the repo. No build step; framework "Other". 

## Customize
- Names, date, time, venue, address, map link: edit the text in `index.html`.
- **Countdown target**: change `var T=new Date('2027-03-13T19:00:00+03:00')` in the `<script>`. Use your timezone offset.
- **Date shown**: "Saturday, 13 March 2027"; **time**: "7:00 PM to 9:00 PM".
- **Photos**: replace `images/hero.png`, `images/moment1-3.png`.
- **Font**: Kalam (Google Fonts) for a consistent typeface across mobile and desktop.
- **Guestbook**: client-side, saved in the visitor's browser `localStorage` under key `amr-shahd-guestbook`. Nothing is sent to any server. 
- **Share invitation**: uses the browser's native share sheet (`navigator.share`) or copies the link to the clipboard.

## Details
- **Couple**: Amr & Shahd
- **Date**: Saturday, 13 March 2027
- **Time**: 7:00 PM to 9:00 PM
- **Venue**: The View Hall, Al-Jalaa Club (نادي الجلاء), Baghdad, Iraq
- **Map**: https://maps.app.goo.gl/YRzbHREw3ERjb4RT7
