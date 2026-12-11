<p align="center">
  <img src="MeridiMeet.jpg" alt="MeridiMeet" width="100%">
</p>

# 🌐 MeridiMeet — Multi-Timezone Scheduler

> No ads. No signup. Just schedule.

Built from real-life experience, through trial and error together with AI.

**MeridiMeet** is a free, real-time timezone scheduler built for global teams, gaming clans, and anyone coordinating across timezones.

🔗 **[Try it now → meridibrand.com/meet](https://meridibrand.com/meet)**

---

## 🌐 Visit Us

**[meridibrand.com](https://meridibrand.com)** — Our official home since November 1st, 2026.

---

## ✨ Features

| Feature | Description |
|---------|-------------|
| 🌍 **Auto Timezone Detection** | Detects your timezone automatically — no manual setup |
| 🔄 **Instant Time Conversion** | See meeting times in everyone's local time |
| 🌍 **Show My Time** | Switch the board between the organizer's time and your own |
| 🔥 **Real-Time Sync** | All responses sync live via Firebase — everyone sees the same board |
| 🔗 **Short URL Sharing** | Clean `?id=xxx` links instead of long encoded URLs — copy the link again anytime |
| 👑 **Smart Best Time** | Tied scores all get 👑 — no one gets left out. Head count (⭕ · 🔺) on every slot |
| 📅 **Add to Calendar** | Save the 👑 BEST slot as an .ics file — opens in each person's own time zone, no server |
| 🎨 **6 Themes** | Light: ☀️ Clear Sky · 🍵 Gentle · 🌿 Fresh Green / Dark: 🌙 Starlight · 🌇 Dusk · ✨ Firefly — shared with other Meridi tools on this device |
| ⌨️ **Keyboard & Mobile Friendly** | Type your name, press Enter, then answer with 1 · 2 · 3 keys on PC; big ⭕🔺✖️ buttons on phones |
| 🎮 **Built for Gaming & Global Teams** | Perfect for Discord clans, guilds, and international meetups |
| 🆓 **100% Free** | No hidden fees. No premium tier. Free forever. |
| 🚫 **No Ads** | Zero ads. No tracking cookies. Only an anonymous page-view count via GoatCounter. |
| 📝 **No Signup Required** | No account needed. Just open and use. |
| 🌐 **Auto Language Switch** | Switches between English and Japanese based on your browser |
| 📋 **One-Click Share** | Generate a timezone-converted URL and share via clipboard |

---

## 🔒 Privacy

- Event names, time slots and responses are stored in **Firebase Realtime Database** so that everyone with the link sees the same board.
- The calendar file (.ics) is made in your browser — nothing is sent to a server.
- No account, no email, no ads.
- Only an anonymous page-view count via [GoatCounter](https://www.goatcounter.com/).

---

## 🎯 Who is this for?

- 🎮 **Gamers** — Coordinate raid times, scrims, and clan events across timezones
- 💬 **Discord Communities** — Plan events without timezone confusion
- 🌏 **Remote Teams** — Schedule meetings with global colleagues
- 🍻 **Friends Abroad** — Plan online hangouts with overseas friends
- 🏆 **Tournament Organizers** — Build the bracket with MeridiPlay, then press 📅 "Pick a time" on any match to open MeridiMeet with the match name filled in
- 👥 **Anyone** — Who's ever struggled with "What time is that in my timezone?"

---

## 🚀 How to Use

1. **Enter your event name** and description
2. **Select candidate dates** from the calendar
3. **Add time slots** (30-min intervals)
4. **Choose a category** (Business, Social, Gaming, Sports, or custom)
5. **Click "Generate URL"** — a short Firebase-powered link is copied to your clipboard
6. **Share the link** — recipients respond with ⭕🔺✖️ and see results in real-time
7. **Add the 👑 BEST time to your calendar** with one tap

That's it. No signup. No install. No hassle.

---

## 📜 Changelog

### ⌨️ v2.1.1 — 2026-12-11
- New: press Enter in the name box to jump to the first time slot, then answer with 1 · 2 · 3 — no mouse needed<br>
- Enter while converting Japanese text (IME) does nothing; on phones it just closes the keyboard<br>

### 🎨 v2.1.0 — 2026-12-11
- New: 6 shared Meridi themes — Light: ☀️ Clear Sky · 🍵 Gentle · 🌿 Fresh Green / Dark: 🌙 Starlight · 🌇 Dusk · ✨ Firefly<br>
- New: 🎨 Theme button (top right) opens a 3×2 picker; your choice is shared with other Meridi tools on this device<br>
- New: keyboard friendly — arrow keys to choose, Esc to close<br>
- Changed: colors change smoothly; buttons are 48 px or larger<br>
- Changed: your old Light/Dark choice carries over (Light → 🌿 Fresh Green, Dark → ✨ Firefly)<br>

### ☕ v2.0.3 — 2026-11-24
- Changed: after your link is created, the message now stays 2 s (was 3 s) before opening the board<br>
- Changed: press OK to go to the board right away — no more waiting<br>

### 📅 v2.0.2 — 2026-11-24
- New: 📅 "Add to calendar" for the 👑 BEST slot — a small .ics file made on the spot (no server). Pick the length (30 min – 3 h). Opens in each person's own time zone
- New: 🌍 "Show my time" switches the board between the organizer's time and your own (remembered on this device)
- New: head count on each slot (⭕ 2 · 🔺 0), also on the 👑 BEST row
- New: 🔗 copy the event link again from the board (for adding people later)
- New: ☀️ Light mode for everyday use (top-right button, remembered; green dark stays the default)
- New: ⌨️ keyboard answers on PC — 1 ⭕ · 2 🔺 · 3 ✖️, ↑↓ to move
- New: open with `?title=` and `?desc=` to pre-fill the event name and description
- New: 🏆 "Make a tournament bracket" link under the board (MeridiPlay)
- Changed: time slots are listed in time order (older events are re-sorted when opened)
- Changed: 📱 bigger ⭕🔺✖️ buttons and full-width buttons on phones
- Changed: the "link created" message now stays 3 s, with a small ☕ thank-you note
- Fixed: names, comments and time zones are shown as plain text, so symbols like `<` `>` can't break the board

### 🔧 v2.0.1 — 2026-11-09
- Fixed footer links (MeridiLingo / MeridiSync / Support)
- Added link to the official site

### 🔥 v2.0.0 — 2026-11-01
- Firebase Realtime Database integration
- Live response sync across all participants
- Short URL sharing (`?id=xxx`)
- Tied scores show multiple 👑
- Category selection with custom free-input option
- Default 3 time slots

### 🌱 v1.0.0 — 2026-09-10
- Initial release (URL-encoded data sharing)
- Cross-timezone scheduling
- ○△✕ response system with 👑 best time

---

## 🏺 Philosophy

> *"All our tools are vessels. What you fill them with is up to you."*

MeridiMeet is part of **[Meridi Brand](https://meridibrand.com)** — indie tools for people tired of subscriptions.

**No Ads. No Subscriptions. Just Tools.**

---

## 🌐 Meridi Family

| Tool | Description | Link | Live Demo |
|------|-------------|------|-----------|
| 📅 **MeridiMeet** | Multi-Timezone Scheduler | [Gumroad (Free)](https://meridius4.gumroad.com/l/meridimeet) / [BOOTH (Free)](https://meridistore.booth.pm/items/8814602) | [meridibrand.com/meet](https://meridibrand.com/meet) |
| 🐾🪄 **MeridiLingo** | 760+ expressions & AI prompts — Language, Culture & AI Prompt Vocabulary | [Gumroad (Free)](https://meridius4.gumroad.com/l/meridilingo) / [BOOTH (Free)](https://meridistore.booth.pm/items/8992102) | [meridibrand.com/lingo](https://meridibrand.com/lingo) |
| 💻 **MeridiSync** | High-speed snippet manager (Windows) | [Gumroad (&#36;8)](https://meridius4.gumroad.com/l/meridisync) / [BOOTH (¥1,000)](https://meridistore.booth.pm/items/8790105) | [Try Free](https://meridi-support.github.io/meridisync-demo/) |
| 🌌 **MeridiStars** | Planetarium — 88 constellations, 150 deep-sky objects, camera mode & a journey to the black hole | Free | [meridibrand.com/stars](https://meridibrand.com/stars) |
| 🪨 **MeridiGround** | From the sky to Earth's core — rock layers, volcanoes, plate tectonics & 11 world stages | Free | [meridibrand.com/ground](https://meridibrand.com/ground) |
| 🌊 **MeridiDepths** | Dive to the deepest ocean — 230+ sea creatures, shipwrecks & records, 11 deep places | Free | [meridibrand.com/depths](https://meridibrand.com/depths) |
| 🎮 **MeridiPlay** | 18 browser games — casino, fortune-telling, retro candy-shop machines | Free | [meridibrand.com/play](https://meridibrand.com/play) |
| 🧮 **MeridiConvert** | Unit converter, graph-paper drafting & handy calculators | Free | [meridibrand.com/convert](https://meridibrand.com/convert) |
| 🧰 **Meridi Tools** | Ad-free toolbox — timer & scoreboard, text cleaner, TRPG dice, direct QR codes, photo location remover, bill splitter | **Free** | [meridibrand.com/tools](https://meridibrand.com/tools) |
| 🗺️ **MeridiAtlas** | GIS for the Rest of Us | In Development | — |
| 📔 **MeridiDiary** | Your Journey, Your Map | Planned | — |

---

📅 MeridiMeet → 🐾 MeridiLingo → 💻 MeridiSync → 🌌 MeridiStars → 🪨 MeridiGround → 🌊 MeridiDepths → 🎮 MeridiPlay → 🧮 MeridiConvert → 🧰 Meridi Tools → 🗺️ MeridiAtlas → 📔 MeridiDiary

---
## 💬 Feedback & Community

We'd love to hear how you're using MeridiMeet!

- 🌍 [Tell us how you use it](https://github.com/meridi-support/meridi-square/discussions)
- 💡 Feature requests & ideas? [Start a discussion](https://github.com/meridi-support/meridi-square/discussions)
- 🐛 Found a bug? [Open an issue](https://github.com/meridi-support/meridimeet/issues)

Every voice — big or small — is welcome.
日本語でもお気軽にどうぞ！ 🐟

---

## 🔗 Connect

| Channel | Link |
|---------|------|
| 🌐 Official Site | [meridibrand.com](https://meridibrand.com) |
| 💬 Community | [Discussions (meridi-square)](https://github.com/meridi-support/meridi-square/discussions) |
| ☕ Support Us | [Buy Me a Coffee](https://buymeacoffee.com/meridius) |
| 📧 Contact | meridisupport@gmail.com |

---

## 📄 License

MIT License — Use it, modify it, share it. 🐟 Keep swimming.

---

*No Ads. No Subscriptions. Just Tools.* 🐾

**Meridi Brand © 2026 — Since November 1st, 2026**
