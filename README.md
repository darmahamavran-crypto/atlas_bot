# Atlas Bot Manager (v8.3)

**Atlas** is a Rubika (the Iranian messaging app) group & channel management bot with a built-in Flask web control panel, a coin economy, mini-games, and anti-repeat offline content (jokes, fortunes, facts, stories...).

Built with [rubpy](https://github.com/Mester-Root/rubpy).

> ⚠️ This bot is for **Rubika**, not Bale, Telegram, or any other platform.

---

## ✨ Features

### 🛡️ Group Management
- Locks: link, forward, swear words, photo, video, file, sticker, voice, music, hashtag, user ID, phone number, English text, GIF — each toggleable independently
- Member actions: kick, ban/unban, promote/demote admin, mute/unmute
- Warning system with configurable threshold and warning removal
- Bot-admin permission tiers (regular / special), admin list, admin mention/call
- Bot ownership transfer within a group
- Custom welcome/goodbye messages, group rules, group banner
- Anti-bot captcha for new members
- Custom nicknames ("لقب") / display name ("اصل") registration, user profile/info card
- Group & personal stats
- Inappropriate word filter (warns without deleting)

### 📢 Channel Management
- Bot joins a channel and verifies admin status
- Automated "activity" posting — sends a set number of posts of a chosen content type (e.g. `فعالیت کانال @user 5 بیو`)

### 🚨 Community Reporting
- Users can report another member by replying + "گزارش"
- Auto-ban once a report threshold is reached; notifies the most active admin

### 🎭 Offline Entertainment (with anti-repeat logic)
Jokes, fortune/poetry ("فال"), facts, stories, confessions, motivational texts, bios, challenges — plus Google search links for images/music/videos. A fingerprint-based "recently shown" cache avoids repeating the same content back-to-back.

### 🎮 Mini-Games
- Number guessing, rock-paper-scissors, dice, coin flip, color guess
- **Hunter ("شکارچی")** — 2–6 player elimination game
- **Explosion Duel ("دوئل انفجار")** — 1v1 heart/bomb duel
- **Explosion / Dynamite ("انفجار / دینامیت")** — pick-the-right-option game with a leaderboard

### 🪙 Coin Economy
Daily coins, coin transfers between users, custom title purchase, color purchase, special game unlocks, balance tracking

### 💬 Anonymous Chat
Anonymous 1:1 conversation relay between users, with cancel support

### 🌐 Web Control Panel (Flask)
- Login via Rubika phone number + SMS verification code
- Multi-account support (manage several Rubika accounts from one panel)
- Start/stop the bot from the dashboard

---

## 📦 Requirements

```bash
pip install -U rubpy flask flask-login pycryptodome
```

- Python 3.9+
- A Rubika account (phone number + SMS login via the web panel)

## 🚀 Running

```bash
python atlas_bot_v83_1.py
```

On first run, open the web panel at `http://localhost:5000`, log in with your Rubika phone number, and verify the SMS code. The bot starts automatically once a valid session exists on future runs.

---

## ⚠️ Security Notes Before Deploying Publicly

A few things worth fixing before you run this on a public server or share it widely:

1. **Session "encryption" is not real encryption.** `SessionSecurityManager` uses a simple XOR cipher with a predictable key. Since the algorithm is public (it's in this repo), anyone who gets a copy of `rubika_bot.db` could recover the Rubika session token. Consider replacing it with real encryption (e.g. AES) keyed on a secret the user supplies, not a hardcoded fallback.
2. **The web panel binds to `0.0.0.0` by default.** If you run this on a VPS without a firewall, the control panel is reachable from the internet. Consider binding to `127.0.0.1` and putting it behind a reverse proxy with HTTPS if you need remote access.
3. Remove any personal credentials or passwords left in code comments before publishing.

---

## 📄 License

*(Add your preferred license here, e.g. MIT.)*

## 👤 Developer

Developer: `@Actiomoviess`
Channel: https://t.me/ShadeNovaz
