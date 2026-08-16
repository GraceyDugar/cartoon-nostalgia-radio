# शाम के ५ बजे 📺

**Homework baad mein. Pehle cartoon.**

A tiny nostalgia machine that recreates a 2000s Indian evening — when 5pm meant
cartoons on the living-room TV, and nothing else in the world mattered.

Click the TV. It decides what plays. No skip button —
*remote papa ke paas hai.* 😌

<img width="1600" height="747" alt="WhatsApp Image 2026-08-16 at 22 23 24" src="https://github.com/user-attachments/assets/5dac3dcd-1af9-4b62-bdb5-8f8eaecd3075" />


<!-- SCREENSHOT HERE — drag your screenshot into this spot while editing on GitHub -->

## 🔗 Live

**[→ Watch it here](https://5bajekacartoon.netlify.app)** *(update this link after deploying)*

## ✨ What it does

- Plays a hand-picked loop of 2000s Hindi cartoon theme songs (Shinchan, Doraemon, Ninja Hattori & friends)
- Shuffles the queue itself — you watch what the TV decides, like the old days
- Live clock, "kids watching" counter, and a now-playing bar with song info
- Optional ad-break jingles between songs, like real TV
- One single HTML file. No build, no framework, no API keys.

## 🛠 How it works

- Music streams via the **YouTube IFrame Player API** (keyless) — nothing is hosted or re-uploaded
- Song titles/thumbnails come from YouTube's public embed data
- Everything else is vanilla HTML/CSS/JS

## 🎵 Add your own songs

Open `index.html`, find the `SONGS` list at the top of the `<script>`,
and paste YouTube video IDs (the part after `v=` in a video's link):

```js
const SONGS = [
  "VIDEO_ID_1",
  "VIDEO_ID_2",
];
```

> Note: music only plays when the page is served from a web address
> (Netlify, GitHub Pages, or a local server) — not from a double-clicked file.

## 🙏 Inspired by

[saloon.wtf](https://saloon.wtf) by Yash Bhardwaj — the site that proved
a memory can be a website.

## 📄 License

MIT — take it, remix it, build your own childhood.
