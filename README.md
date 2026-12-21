# Christmas Game Night — 4-in-1 Projector Edition

A single-file, 16:9 projector-ready holiday game night web app (`index.html`) designed for physical **Red vs. Blue** game-show buzzers — built with Tailwind CSS (CDN), vanilla JavaScript, HTML5 Canvas/SVG, and Web Audio API (no external audio files, no build step).

## Game Night Modes (2×2 Hub)

1. **Christmas Family Feud**: Red Buzzer vs. Blue Buzzer stage with Face-Off, Play or Pass, 1×/1×/2×/3× multipliers, 3-strike Steal, Sudden Death, Final Feud to 200, and two separate holiday packs (**Christmas Eve — In-Laws** & **Christmas Day — Brother's**) with a `localStorage` JSON editor.
2. **Christmas Jeopardy!**: Two separate 5×5 holiday boards (`$100`–`$500`), **Double Jeopardy (2×)** toggle, 2 hidden **Daily Doubles** per game with wager validation, full-screen Red/Blue buzzer clue modal + 15s Shot Clock, 4-step **Final Jeopardy** with secret wagers and 30s timer, plus a `localStorage` Jeopardy JSON editor.
3. **The Price Is Right: Holiday Edition (7 Classic Pricing Games)**:
   - **One Bid** (closest without going over, `+$500` exact-bid bonus, overbid fail-horn re-bid)
   - **Higher or Lower** (Red/Blue buzzer duel with `R`/`B` keys)
   - **Plinko!** (earn up to 5 chips via 2-digit small-item prompts + interactive HTML5 `<canvas>` pegboard with bouncing physics & `$100–$10,000` slots)
   - **Cliff Hangers!** (animated 25-step snowy mountain + Santa climber with rising yodel notes, `+$2,500` survival bonus, and cliff tumble at 26+)
   - **Punch-a-Bunch!** (earn up to 4 punches + 25-circle glowing shuffled board `$50–$5,000` with authentic Keep or Pass flow)
   - **Range Game!** (gliding `$150` red window over a `$600` scale with `Space` to stop & lock)
   - **Holiday Showcase Showdown** (3-item masked secret total bid finale)
   - Includes both **Christmas Eve** and **Christmas Day** packs, quick Active Team (Red/Blue) toggle, and an `Edit Price Packs (JSON)` modal (`localStorage`).
4. **Epic Buzzer Scoreboard (Box Trivia Mode)**: Oversized Red vs. Blue scoreboard for physical *Epic Game Show* trivia cards — `+1` / `+5` / `+10` / `−1` scoring, optional **15-second Shot Clock**, and **Red / Blue Buzzed First!** spotlight highlights with Web Audio chime and border flash.

## Deploy to GitHub Pages (1-Line Setup)

Push `index.html` to a GitHub repository's `main` branch and enable **Settings → Pages → Source: Deploy from a branch (`main` / `/ (root)`)** to publish live at `https://<your-username>.github.io/<repo-name>/`.

## Controls & Shortcuts

- **Family Feud**: Type & press `Enter` (fuzzy matching), click any tile, `1`–`8` reveal tile, `X` strike buzzer.
- **Christmas Jeopardy!**: Click any dollar tile to open; inside the clue modal press `R` (Red Buzzed) or `B` (Blue Buzzed).
- **The Price Is Right**: `R` / `B` in Higher or Lower; `Space` to Start/Stop Range Game; click top arrows or directly on the Plinko canvas to drop chips.
- **Epic Buzzer Scoreboard**: `R` Red Buzzed First, `B` Blue Buzzed First, `C` Clear highlight, `Space` Start/Pause 15s Shot Clock.
