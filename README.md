# 🎄 Tombola! (1–90)

A festive, single-file HTML **Tombola (1–90)** built for TVs and projectors — with a 3D tumbling lottery sphere, color-matched 90-number board, 3-second suspense draw animation, **4-language support (English, Italian, Polish, Spanish — solo or bilingual)**, Italian prize celebrations, and an optional **Phone Remote Control**!

## ✨ Features
- **3-Part TV Layout (16:9 fullscreen, zero scrolling):**
  - **Left half:** 3D animated rotating lottery sphere with colored numbered balls (1–90) and smooth physics.
  - **Top right:** Full 1–90 board where each drawn cell lights up in the exact color of the drawn ball.
  - **Bottom right:** Giant last-drawn number with spoken number words and recent draw history.
- **Language Picker Before Starting:** Pick **1 language** or combine **any 2 languages simultaneously** from:
  - 🇮🇹 **Italiano** (`IT`)
  - 🇬🇧 **English** (`EN`)
  - 🇵🇱 **Polski** (`PL`)
  - 🇪🇸 **Español** (`ES`)
  - Switch languages anytime mid-game using the `🌐` button.
- **3-Second Suspense Draw Animation:** Fast sphere vortex → mystery `?` ball drops from the top chute with drumroll suspense → giant fullscreen reveal with Santa hat, confetti, and sound effects (all synthesized offline via Web Audio API).
- **Phone Remote Control (optional):** Click **`📱 Remote`** on the TV to show a QR code & 4-digit code — scan it on your phone to draw numbers and trigger prize celebrations from the couch.
- **Classic Italian Prize Celebrations (with confetti, fireworks & happy music):** Triggered discreetly via keyboard or Phone Remote.
- **Auto-Save:** Drawn numbers are saved in `localStorage` so an accidental refresh won't lose your game.

---

## 🚀 Easy Ways to Use It

### Option 1: Play directly on GitHub Pages (easiest)
Just open the live GitHub Pages link on your TV browser or laptop connected to the TV:
> **https://bartino.github.io/Tombola/**

1. Choose **1 or 2 languages** and click **Start**.
2. Press **`F`** (or click **TV**) for fullscreen.
3. Optional: Click **`📱 Remote`** and scan the QR code with your phone to control the game remotely.

### Option 2: Download & open `index.html` offline
No server, no build step, no installation required:
1. Download [`index.html`](./index.html) (click the file → **Download raw file**).
2. Double-click `index.html` to open it in any modern browser (Chrome, Firefox, Edge, Safari).
3. Works **100% offline**! *(Phone Remote syncing uses a live internet connection.)*

### Option 3: Self-host anywhere (GitHub Pages, Netlify, Grav, etc.)
Drop `index.html` on any static host — both the TV view (`index.html`) and the Phone Remote (`index.html?remote=CODE`) run from the same single file.

---

## ⌨️ Keyboard Shortcuts

| Key | Action |
| :--- | :--- |
| `Space` / `Enter` | Draw the next number |
| `F` | Toggle fullscreen (TV mode) |
| `M` | Mute / unmute audio |
| `2` | 🎉 **AMBO!** celebration *(Italian)* |
| `3` | 🎉 **TERZINA!** celebration *(Italian)* |
| `4` | 🎉 **QUARTINA!** celebration *(Italian)* |
| `5` | 🎉 **CINQUINA!** celebration *(Italian)* |
| `T` | 🎆 **TOMBOLA!** crazy celebration + confetti cannons + happy music *(Italian)* |
| `Esc` / click | Close celebration overlay |

---

## 📄 License
MIT License — free to use, share, and customize for your game nights!
