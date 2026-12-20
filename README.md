# Christmas Game Night — Family Feud & Epic Buzzer

A single-file, 16:9 projector-ready holiday game night web app (`index.html`) designed for physical **Red vs. Blue** game-show buzzers — built with Tailwind CSS (CDN), vanilla JavaScript, and Web Audio API (no external audio files, no build step).

## Game Night Modes

1. **Christmas Family Feud**: Red Buzzer vs. Blue Buzzer stage with Face-Off, Play or Pass, 1×/1×/2×/3× multipliers, 3-strike Steal, Sudden Death, Final Feud to 200, and two separate holiday packs (**Christmas Eve — In-Laws** & **Christmas Day — Brother's**) with a `localStorage` JSON editor.
2. **Epic Buzzer Scoreboard (Box Trivia Mode)**: Oversized Red vs. Blue scoreboard for physical *Epic Game Show* trivia cards — `+1` / `+5` / `+10` / `−1` scoring, optional **15-second Shot Clock**, and **Red / Blue Buzzed First!** spotlight highlights with Web Audio chime and border flash.

## Deploy to GitHub Pages (1-Line Setup)

Push `index.html` to a GitHub repository's `main` branch and enable **Settings → Pages → Source: Deploy from a branch (`main` / `/ (root)`)** to publish live at `https://<your-username>.github.io/<repo-name>/`.

## Controls & Shortcuts

- **Family Feud**: Type & press `Enter` (fuzzy matching), click any tile, `1`–`8` reveal tile, `X` strike buzzer.
- **Epic Buzzer Scoreboard**: `R` Red Buzzed First, `B` Blue Buzzed First, `C` Clear highlight, `Space` Start/Pause 15s Shot Clock.
