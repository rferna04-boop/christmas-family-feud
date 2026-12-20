# Christmas Family Feud

A single-file, projector-ready Christmas Family Feud web game (`index.html`) built with Tailwind CSS (CDN), vanilla JavaScript, and Web Audio API — no external audio files and no build step required.

## Deploy to GitHub Pages (1-Line Setup)

Push `index.html` to a new GitHub repository's `main` branch, then enable **Settings → Pages → Source: Deploy from a branch (`main` / `/ (root)`)** to publish it live at `https://<your-username>.github.io/<repo-name>/`.

## Controls & Shortcuts

- **Type & Press `Enter`**: Fuzzy-match team guesses against survey answers and synonyms.
- **Click any Tile**: Directly flip and reveal an answer.
- **`1`–`8`** (when not typing in an input): Flip tile #1–#8.
- **`X`** (when not typing in an input): Trigger the wrong-answer buzzer and animated Red X strike overlay.
- **`Edit Questions (JSON)`**: Customize both the **Christmas Eve Pack (In-Laws)** and **Christmas Day Pack (Brother's)** in `localStorage`, or reset to defaults anytime.
