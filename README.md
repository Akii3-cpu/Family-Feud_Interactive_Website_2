# 🎤 Family Feud — Interactive Host Board

A single-file, browser-based **Family Feud** game board built for the **Anime Holics Organization**. No installs, no backend, and no dependencies: just open the page and host your game.

🔗 **Live site:** https://akii3-cpu.github.io/Family-Feud_Interactive_Website_2/

---

## ✨ Features

### Main Game Board
- Classic dark blue grid theme with glowing gold and red accents
- Flip-card answer slots (up to 8 per question) that reveal the answer and its points
- Live **Round Total** display with **1×, 2×, 3×** point multipliers
- **Strike system**: full-screen red "X" overlay with a buzzer, up to 3 strikes
- Two-team scoreboard with editable team names and an "Award Round Points" button

### Unlimited Question Deck
- Add, edit, reorder, and delete as many survey questions as you like
- **Next / Previous** navigation that clears strikes and flipped cards but keeps team scores
- Import / export the whole deck as JSON

### ⚡ Fast Money Mode
- Side-by-side **Player 1** and **Player 2** boards with 5 questions each
- Countdown timers: **20 seconds** for Player 1 and **25 seconds** for Player 2, with a ticking warning in the last 5 seconds
- **Duplicate Answer** double-buzzer with an on-screen "Try Again" banner
- Type answers and points live, or pre-fill them in the Admin Panel and reveal them one by one
- Real-time **Total Combined Score** with a **200-point target** indicator

### Admin Panel
- Slide-over editor for questions, answers, points, multipliers, team names, and the 5 Fast Money questions

### Sound Effects
All audio is synthesized with the Web Audio API, so there are no external sound files: reveal "ding", strike buzzer, face-off buzzer, countdown tick, and double buzzer.

---

## ⌨️ Keyboard Shortcuts

| Key | Action | Mode |
|-----|--------|------|
| `Space` | Trigger a strike (X) | Main Board |
| `1` – `8` | Flip answer slot 1–8 | Main Board |
| `N` / `P` | Next / previous question | Main Board |
| `R` | Reset the current round (flips and strikes) | Main Board |
| `T` | Start Player 1 timer | Fast Money |
| `D` | Duplicate answer double buzzer | Fast Money |
| `M` | Switch between Main Board and Fast Money | Both |
| `E` | Open / close the Admin Panel | Both |
| `Esc` | Close the Admin Panel | Both |

> Hotkeys are paused while you're typing in a text field.

---

## 🚀 Getting Started

**Play online:** open the live site link above.

**Run locally:**
1. Download or clone this repository
   ```bash
   git clone https://github.com/Akii3-cpu/Family-Feud_Interactive_Website_2.git
   ```
2. Open `index.html` in any modern browser

---

## 🧩 Tech Stack

- HTML5, CSS3, and vanilla JavaScript in a single `index.html`
- Web Audio API for sound effects
- Google Fonts (Anton and Archivo)
- Hosted on GitHub Pages

---

## 📝 Notes

- Game state lives in the browser only. Refreshing the page resets scores and returns to the preset questions, so use **Export** in the Admin Panel to save your deck.
- Each visitor gets their own independent session, so multiple people can use the site at the same time without affecting each other.

---

## 👤 Author

Made by **Akii3-cpu** for the Anime Holics Organization.
