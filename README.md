# 🍅 Tomo ₍ᐢ•ﻌ•ᐢ₎

A cozy, customizable Pomodoro study timer that lives in one HTML file ☕✨
Live at **https://tomo.pc.ci** (◕‿◕)♡

---

## What's inside ʕ•ᴥ•ʔ

- ⏱️ **Pomodoro timer** with custom focus and break lengths, and quick combos like 25/5 and 50/10
- ⏲️ **Stopwatch** with laps, right next to the timer (ﾉ◕ヮ◕)ﾉ
- 📚 **Subjects** so you can track what you study
- 📊 **Analytics** with daily and monthly records, streaks and subject breakdowns
- 🎨 **Appearance** with theme presets, your own colors, wallpapers, video backgrounds, saved looks and a reset button
- 🖼️ **Dock icons** with Classic and Flat styles, or your own images
- 🎧 **Music** with relaxing sounds, plus Spotify songs and playlists you can save
- ✍️ **Notepad** for longer writing, with autosave, word count and download
- 🏆 **Profile and leaderboard** with levels, badges and an opt-in weekly board ᕙ(⇀‸↼‶)ᕗ
- 📝 **Sticky notes** you can drag, resize and rotate, plus images and PDFs (drag, drop or paste them in!)
- 🐱🐶🐰🦆 **Pets** that follow your mouse, love pets and nap when you're away ฅ^•ﻌ•^ฅ
- 💳 **Tomo Pass** with a café-order recovery phrase and a QR loyalty card that renews every hour
- 💾 Autosave, so a refresh won't lose your timer

---

## Run it (づ｡◕‿‿◕｡)づ

1. Put `index.html` on any static host (GitHub Pages works great).
2. Open it in your browser. That's it!

> 🎵 The Spotify player works when Tomo runs on your own site or device.

---

## Sync with Tomo Pass (optional) (•‿•)

Tomo Pass syncs your records between devices with no email and no password.
Your data is encrypted on your device before it leaves, so the server only stores scrambled data 🔒

To use your own sync server:

1. Create a Cloudflare Worker and paste in `tomo-sync-worker.js`.
2. Add a KV namespace and bind it with the variable name `TOMO`.
3. Put your Worker address in the `SYNC` line of `index.html`, and your site's address in `ORIGINS` at the top of the Worker.

---

## Credits (っ˘ω˘ς)

- 💻 Made by **Zen**, GitHub: [@zenformality](https://github.com/zenformality)
- 🤖 Built together with **Claude**, an AI assistant by [Anthropic](https://www.anthropic.com)
- 🔳 QR codes by [qrcode-generator](https://github.com/kazuhikoarase/qrcode-generator)

Happy studying! ٩(◕‿◕｡)۶ 🍅☕
