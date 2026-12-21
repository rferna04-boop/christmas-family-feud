# Christmas Game Night — 7-in-1 Projector Edition

A single-file, 16:9 projector-ready holiday game night web app (`index.html`) designed for physical **Red vs. Blue** game-show buzzers — built with Tailwind CSS (CDN), vanilla JavaScript, HTML5 Canvas/SVG, and Web Audio API (no external audio files, no build step).

## Game Night Modes (7-in-1 Hub)

1. **Christmas Family Feud**: Face-Off, Play or Pass, 1×/1×/2×/3× multipliers, 3-strike Steal, Sudden Death, Final Feud to 200, and two separate holiday packs (**Christmas Eve — In-Laws** & **Christmas Day — Brother's**) with a `localStorage` JSON editor.
2. **Christmas Jeopardy!**: Two separate 5×5 holiday boards (`$100`–`$500`), **Double Jeopardy (2×)**, 2 hidden **Daily Doubles** per board, full-screen Red/Blue buzzer clue modal + 15s Shot Clock, 4-step **Final Jeopardy**, and a `localStorage` JSON editor.
3. **The Price Is Right: Holiday Edition (7 Classic Games)**: **One Bid**, **Higher or Lower**, **Plinko!** (canvas physics), **Cliff Hangers!** (animated 25-step snowy mountain + Santa climber), **Punch-a-Bunch!** (25-circle board + Keep/Pass), **Range Game!** (gliding `$150` window), and **Holiday Showcase Showdown**, plus a `localStorage` JSON editor.
4. **Wheel of Fortune: Holiday Edition**: Animated 16-wedge HTML5 `<canvas>` holiday wheel (`$200–$1,000`, `BANKRUPT`, `LOSE TURN`, `FREE PLAY`), 4-row classic letter board, clickable & keyboard A–Z letters, **Buy a Vowel ($250)**, **Solve Puzzle**, `Reveal Letter` helper, two separate 8-puzzle holiday packs, and a `localStorage` JSON editor.
5. **Finish the Line: Christmas Songs & Movies (Buzzer Blitz)**: 16 distinct holiday lyrics & movie quotes per pack (32 total), `All | Songs | Movies` filters, `Shuffle Deck`, optional `Show Source Title`, Red/Blue buzzer spotlight (`R`/`B`), 15s Shot Clock, `Bonus +1 (Sang / Acted It!)`, `Wrong / Steal`, and a `localStorage` JSON editor.
6. **White Elephant: Turn Spinner & Chaos Wheel**: Side-by-side animated HTML5 `<canvas>` Turn Spinner (Eve & Day player presets, Auto-remove, manual Remove, Reset All Names) and Chaos / Twist Wheel (`PICK NEW`, `STEAL ANY!`, `SWAP LEFT`, `SWAP RIGHT`, `BLIND TRADE`, `SHIELD 🔒`, `PASS LEFT!`, `PICK & LOCK`, customizable wedges), `Spin Both!` sequencing, oversized Chaos Card spotlight, and a collapsible `localStorage`-persisted live Gift & 3-Steal Lock Tracker (`2` or `3` max steals).
7. **Epic Buzzer Scoreboard (Box Trivia Mode)**: Oversized Red vs. Blue scoreboard for physical *Epic Game Show* trivia cards — `+1` / `+5` / `+10` / `−1` scoring, optional **15-second Shot Clock**, and **Red / Blue Buzzed First!** spotlight highlights.

## Deploy to GitHub Pages (1-Line Setup)

Push `index.html` to a GitHub repository's `main` branch and enable **Settings → Pages → Source: Deploy from a branch (`main` / `/ (root)`)** to publish live at `https://<your-username>.github.io/<repo-name>/`.

## Controls & Shortcuts

- **Family Feud**: Type & press `Enter` (fuzzy matching), click any tile, `1`–`8` reveal tile, `X` strike buzzer.
- **Christmas Jeopardy!**: Click any dollar tile; inside clue modal press `R` (Red Buzzed) or `B` (Blue Buzzed).
- **The Price Is Right**: `R` / `B` in Higher or Lower; `Space` to Start/Stop Range Game; click top arrows or Plinko canvas to drop chips.
- **Wheel of Fortune**: Click `Spin Wheel`, then press `A`–`Z` (or click letters), `Buy Vowel ($250)`, or type in **Solve Puzzle**.
- **Finish the Line**: `R` Red Buzzed, `B` Blue Buzzed, `Reveal Line`, `Bonus +1`, `Wrong / Steal`.
- **White Elephant**: `Spin Turn`, `Spin Chaos!`, or `Spin Both!`; `Manage Players` (Eve/Day presets); `Edit Wedges`; log opened gifts and click `+ Steal` to auto-lock at 2 or 3 steals.
- **Epic Buzzer Scoreboard**: `R` Red Buzzed First, `B` Blue Buzzed First, `C` Clear highlight, `Space` Start/Pause 15s Shot Clock.
