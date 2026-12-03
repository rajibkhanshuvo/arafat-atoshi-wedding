# Arafat & Atoshi — The Wedding (Emerald & Gold edition)

Premium, fully responsive wedding invitation. One `index.html`, no build step.

## Customize
`index.html` এর একদম উপরে `CONFIG` অংশে সব কিছু:
- `palette`: `"emerald"` (default) · `"royal"` (maroon) · `"noir"` (black & gold)
- নাম, বাবা-মা, তারিখ (`date`), ভেন্যু, ম্যাপ লিংক
- `music`: `assets/music.mp3` (already added — seal এ চাপ দিলে auto play, নিচের ডান কোণের বাটনে mute/unmute)
- `groom.photo` / `bride.photo`: `assets/groom.webp`, `assets/bride.webp` (edited portraits — খালি রাখলে নামের প্রথম অক্ষর দেখাবে)
- `events`, `gallery`, `rsvp.whatsapp` — খালি থাকলে সেকশন লুকানো থাকে

## Live on GitHub Pages
```bash
git init
git add .
git commit -m "Wedding invitation"
git branch -M main
git remote add origin https://github.com/YOUR-USERNAME/YOUR-REPO.git
git push -u origin main
```
Repo → Settings → Pages → Branch: `main` / `(root)` → Save →
`https://YOUR-USERNAME.github.io/YOUR-REPO/`
