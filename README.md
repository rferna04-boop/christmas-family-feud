# Christmas Game Night — 4-in-1 Projector Edition

A single-file, 16:9 projector-ready holiday game night web app (`index.html`) designed for physical **Red vs. Blue** game-show buzzers — built with Tailwind CSS (CDN), vanilla JavaScript, and Web Audio API (no external audio files, no build step).

## Game Night Modes (2×2 Hub)

1. **Christmas Family Feud**: Red Buzzer vs. Blue Buzzer stage with Face-Off, Play or Pass, 1×/1×/2×/3× multipliers, 3-strike Steal, Sudden Death, Final Feud to 200, and two separate holiday packs (**Christmas Eve — In-Laws** & **Christmas Day — Brother's**) with a `localStorage` JSON editor.
2. **Christmas Jeopardy!**: Two separate 5×5 holiday boards (`$100`–`$500`), **Double Jeopardy (2×)** toggle, 2 hidden **Daily Doubles** per game with wager validation, full-screen Red/Blue buzzer clue modal + 15s Shot Clock, 4-step **Final Jeopardy** with secret wagers and 30s timer, plus a `localStorage` Jeopardy JSON editor.
3. **The Price Is Right: Holiday Edition**: Two separate holiday packs with 6 **One Bid** items (closest without going over, `+$500` exact-bid bonus, overbid fail-horn re-bid), 5 **Higher or Lower** Red/Blue buzzer duels (`R`/`B` hotkeys), a 3-item **Holiday Showcase Showdown** finale, and an `Edit Price Packs (JSON)` modal (`localStorage`) with optional `imageUrl` support.
4. **Epic Buzzer Scoreboard (Box Trivia Mode)**: Oversized Red vs. Blue scoreboard for physical *Epic Game Show* trivia cards — `+1` / `+5` / `+10` / `−1` scoring, optional **15-second Shot Clock**, and **Red / Blue Buzzed First!** spotlight highlights with Web Audio chime and border flash.

## Deploy to GitHub Pages (1-Line Setup)

Push `index.html` to a GitHub repository's `main` branch and enable **Settings → Pages → Source: Deploy from a branch (`main` / `/ (root)`)** to publish live at `https://<your-username>.github.io/<repo-name>/`.

## Controls & Shortcuts

- **Family Feud**: Type & press `Enter` (fuzzy matching), click any tile, `1`–`8` reveal tile, `X` strike buzzer.
- **Christmas Jeopardy!**: Click any dollar tile to open; inside the clue modal press `R` (Red Buzzed) or `B` (Blue Buzzed).
- **The Price Is Right**: In Higher or Lower, press `R` (Red Buzzed) or `B` (Blue Buzzed) to lock in your call.
- **Epic Buzzer Scoreboard**: `R` Red Buzzed First, `B` Blue Buzzed First, `C` Clear highlight, `Space` Start/Pause 15s Shot Clock.
