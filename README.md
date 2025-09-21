# Blopify 🎶

**Blopify** is a simple and open-source **Twitch Song Request tool** powered by **Channel Points**.  
Viewers can request songs (title + artist) using rewards, and each track is queued to play **right after the current song**, then your **infinite random playlist** continues seamlessly.

**Baby steps**: Make it work, then make it good. Every part of the system can be redefined depending on real-world constraints.

---

## ✨ Features

- Twitch Channel Points integration (no spam, fair limits).
- Song request queue (FIFO, filters, cooldowns).
- Metadata resolution via Apple Music / iTunes API.
- Windows-first playback bridge (since most streamers use Windows).
- Web overlay: shows **Now Playing** + **Next request**.
- Dockerized for easy deployment.

---

## 🛠 Roadmap

- **Phase 1 (MVP)** — EventSub, basic queue, metadata resolution, overlay.
- **Phase 2** — Anti-spam rules, admin panel, analytics.
- **Phase 3** — Auto "Play Next" (if Apple Developer key available).
- **Phase 4** — Discord integration, public “Top requested” page.
- **Phase 5** — Open-source packaging, community features.

---

## 🚀 Deployment

Blopify runs in **Docker** (API, worker, Redis, DB, frontend).  
A Raspberry Pi or small VPS is enough for hosting.

---

## 📜 License

Licensed under **Apache-2.0**.  
Free to use, modify, and share — with attribution to the original author.

---

## ❤️ Credits

Built for streamers, by streamers.  
Originally created by [Titom / TitomNCL](https://github.com/TitomNCL).
