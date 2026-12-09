# 3D Board Games – Chess & Draughts (Player vs AI)

An interactive, browser-based 3D board game suite featuring **3D Chess** and **3D Draughts** against a multi-level artificial intelligence opponent. Built with **Three.js** for real-time 3D rendering, **Web Workers** for smooth non-blocking AI calculations, and a responsive interface tailored for desktop, iPad, and mobile devices.

---

## 🎮 Included Games

### 1. 3D Chess (`sachy.html`)
* **Full Chess Rules:** Powered by `chess.js`, supporting castling, *en passant*, pawn promotion (with a 3D/modal piece selector), threefold repetition, 50-move rule, and insufficient material detection.
* **Detailed Staunton 3D Pieces:** Custom lathe-sculpted and extruded 3D chess pieces with realistic wood grain textures, felt pads, contact shadows, and capture particle effects.
* **Check Spotlight:** Visual red spotlight and square highlight over the king when in check.

### 2. 3D Draughts (`dama.html`)
* **8×8 Ruleset:** Features mandatory capturing with maximum-capture priority, multi-jump sequences with step-by-step 3D animations, and flying kings across multiple diagonal squares.
* **Custom 3D Pieces:** Lathe-turned wooden draughtsmen that stack into crowned kings upon promotion.

---

## ✨ Key Features

* **8 AI Difficulty Levels:** From Complete Beginner (~600 ELO) up to Master (~2350+ ELO) using Minimax with Alpha-Beta pruning, Quiescence search, and Piece-Square Tables.
* **Hybrid AI Engine:** Automatically runs AI computations in a background **Web Worker** for 60 FPS camera movement, with a seamless fallback to the main thread when opened locally on iOS/iPadOS Safari (`file://`).
* **Live Evaluation Bar:** Real-time position advantage indicator displaying material and positional balance.
* **Tactical Advisor & Threat Detection:**
  * Optional move suggestions highlighting **Best/Strong** (green), **Playable** (orange), and **Blunder/Discouraged** (red) moves with plain-language explanations (supports mouse hover and touch long-press).
  * Optional threat highlighting marking pieces currently under attack.
* **Post-Game Analysis & Move Replay:** Step forward and backward through the game history, inspect move accuracy percentages, and review inaccuracies (`?!`), mistakes (`?`), and blunders (`??`) alongside the engine's recommended alternatives.
* **3D & 2D Camera Views:** Freely orbit and zoom in 3D or switch to a top-down 2D tactical view with one click.
* **Time Controls & Sound Effects:** Supports unlimited play, Blitz (3m, 5m), Rapid (10m), and increment (15m + 10s) clocks, plus synthesized Web Audio API sound effects.
* **Custom Themes & Multilingual UI:** Includes 4 board presets (*Classic Wood*, *Tournament Green*, *Blue Ocean*, *Dark Stone*), custom color pickers, and multi-language support.
* **Mobile & Tablet Friendly:** Automatically collapses the sidebar into a slide-out drawer on iPad and iPhone screens to maximize board visibility.

---

## 🚀 Deployment & Usage

### Running via GitHub Pages (Recommended for iPad / iPhone)
1. Upload `index.html`, `sachy.html`, `dama.html`, and `README.md` to the root of your public GitHub repository.
2. Go to **Settings → Pages**, select the `main` branch (`/ (root)`), and click **Save**.
3. Open the generated `https://<username>.github.io/<repository>/` URL in Safari on your iPad or iPhone and tap **Share → Add to Home Screen** to install it as a full-screen web app.

### Running Locally
Simply open `index.html` in any modern desktop browser (Chrome, Safari, Firefox, Edge).

---

## 🛠️ Technologies & Third-Party Licenses

* **[Three.js (r128)](https://threejs.org/) & OrbitControls** – 3D WebGL rendering and camera controls (*MIT License*).
* **[chess.js (v0.10.3)](https://github.com/jhlywa/chess.js)** – Chess move generation, validation, and PGN/FEN handling (*BSD 2-Clause License*).
* **Web Audio API & Web Workers** – Native browser APIs for procedural sound effects and multithreaded AI search.

---

## 📄 License

This project is open-source and available for personal and educational use. Third-party libraries retain their respective licenses as noted in the source file headers.