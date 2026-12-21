<div align="center">

# KnightSight ♟️

### Unlimited Client-Side Chess Analysis & Game Review

Review and analyze as many chess games as you want — fast, private, and powered directly in your browser by **Stockfish 19**.

[[https://img.shields.io/badge/Live_App-Open_KnightSight-5d9948?style=for-the-badge]](https://chessanalyzer-nine.vercel.app)
[[https://img.shields.io/badge/Engine-Stockfish_19_WASM-2b6cb0?style=for-the-badge]](https://stockfishchess.org/)
[[https://img.shields.io/badge/Terms-Custom_Notice-6b7280?style=for-the-badge]](LICENSE)

[**Live Website**](https://chessanalyzer-nine.vercel.app) · [**Features**](#-feature-tour) · [**Screenshots**](#-screenshots) · [**Engine Settings**](#-stockfish-19-engine) · [**Privacy**](#-privacy) · [**FAQ**](#-faq) · [**Disclaimer**](#-disclaimer)

<img width="1313" height="954" alt="hero" src="https://github.com/user-attachments/assets/20ab7363-f090-4024-b842-ea31ef517e9b" />


</div>

> **Disclaimer:**⚠️ 

KnightSight is an independent educational and experimental project. It is **not official, affiliated with, endorsed by, sponsored by, or owned by Chess.com or the Stockfish project**. All rights to third-party game data, player names, avatars, images, trademarks, logos, and assets displayed in any preview or screenshot belong strictly to their respective owners.

---

## Table of Contents

- [Why KnightSight](#-why-knightsight)
- [Feature Tour](#-feature-tour)
- [Screenshots](#-screenshots)
- [Stockfish 19 Engine](#-stockfish-19-engine)
- [Customization & Audio](#-customization--audio)
- [How to Use](#-how-to-use)
- [Privacy](#-privacy)
- [FAQ](#-faq)
- [Disclaimer](#-disclaimer)
- [Acknowledgements](#-acknowledgements)
- [Terms & License](#-terms--license)

---

## ✨ Why KnightSight

Most chess platforms cap how many full game reviews you can run per day. **KnightSight** runs a multi-threaded **Stockfish 19 Lite WebAssembly** engine right inside your browser so you can explore positions, review games, and inspect every turning point with **no daily review limit** and **no required account**.

- **Unlimited Game Reviews** — Analyze as many games as you want directly in your browser.
- **Full Evaluation Breakdown** — Advantage graph, per-player accuracy, opening detection, and 12 move classifications.
- **Multi-PV Live Analysis** — Up to 5 engine lines with color-coded board arrows and instant FEN inspection.
- **Local Library** — Import via PGN, FEN, or public read-only Chess.com API and save matches to History & Favorites.
- **Deep Customization** — 40 piece sets, 37 board themes, customizable arrows, and synthesized Web Audio move sounds.

---

## 🚀 Feature Tour

| Section | What You Get |
| :--- | :--- |
| **Game Review** | Move-by-move review with an interactive **Advantage Graph** (hover & click to jump to any move), **Accuracy score**, opening name, and end-of-game summary |
| **Move Classifications** | Full 12-category breakdown: *Brilliant, Great, Tricky, Best, Excellent, Good, Book, Forced, Inaccuracy, Mistake, Miss, Blunder* |
| **Live Analysis** | **Stockfish 19 Lite** with `Multi-PV` lines (`BEST`, `2ND`, `3RD`), evaluation bar, **Current FEN** readout, and right-click arrow drawing / square highlighting |
| **Arrow Color Guide** | **Green:** Best engine move (PV1) · **Blue:** 2nd best / forks / user arrows · **Amber:** 3rd best / pins / threats · **Red:** Blunder refutations |
| **Coach Mode** | Commentary summary bubble with optional autoplay (`Show Moves` delay slider `250–2000 ms`) and an optional LLM Coach Hook (disabled by default) |
| **Import & History** | Upload `.pgn` files, paste raw PGN or FEN positions, fetch via public `api.chess.com/pub`, export PGN, and organize **Game History** & **Favorites** locally |
| **Move Timing & Skills** | Optional `[%clk]` time-spent display per move and local tactical pattern accuracy tracking |

---

## 📸 Screenshots

### Game Review & Accuracy Breakdown
<img width="1322" height="959" alt="review" src="https://github.com/user-attachments/assets/b20262f5-f89c-486c-b13d-540d4325f480" />

### Live Multi-PV Analysis & Color-Coded Arrows
<img width="1321" height="957" alt="analysis" src="https://github.com/user-attachments/assets/b0e4cc1a-bc1c-4b0f-904e-f1c8938d6c09" />

### Import Game & Local History
<img width="1314" height="953" alt="import" src="https://github.com/user-attachments/assets/b220f4bb-58d3-4ca2-af5e-971c7a15684b" />

### Stockfish 19 Engine Settings
<img width="1303" height="946" alt="engine" src="https://github.com/user-attachments/assets/b54a88d9-6771-4865-9168-31017827e664" />

---

## ⚡ Stockfish 19 Engine

KnightSight ships with **Stockfish 19 Lite WASM** (~3.44 MB total) and supports Cross-Origin Isolation (`SharedArrayBuffer`) for smooth multi-threaded performance in modern browsers.

| Option | Details |
| :--- | :--- |
| **Active Backends** | `Auto (Multi-threaded Lite WASM → Single-threaded)`, Multi-threaded WASM, Single-threaded WASM, or **Local Native Bridge** (`ws://localhost`) |
| **Depth Presets** | **Fast Pass** (~depth 10) · **Standard** (~depth 13, default) · **Deep** (~depth 16) |
| **Engine Controls** | `Multi-PV` (1–5, default `3`) · `Threads` (1–8, default `2`) · `Hash` (16–256 MB, default `32 MB`) |
| **AI Coach Hook** | Optional LLM commentary toggle (**disabled by default** for fast, free, offline-safe reviews) |

---

## 🎨 Customization & Audio

- **40 Piece Sets** — Switch styles anytime from **Settings → Board & Audio** (plus custom SVG drop-in support).
- **37 Board Themes** — From classic wood and marble to clean tournament and modern palettes.
- **Arrow & Board Controls** — Show Best Move only, Coach Visualizations, Both, or Neither; toggle move classification badges and autoplay speed.
- **Web Audio Sound Effects** — Synthesized crisp cues for move, capture, castle, check, and promotion with adjustable volume.

---

## 🧭 How to Use

1. Open the official site: [**chessanalyzer-nine.vercel.app**](https://chessanalyzer-nine.vercel.app)
2. Click the **Import** icon in the left sidebar.
3. Paste a **PGN**, upload a `.pgn` file, paste a **FEN**, or fetch a game from the public Chess.com API.
4. Switch between **Review**, **Coach**, and **Analysis** to inspect every move.

---

## 🔒 Privacy

- **Client-side analysis:** Stockfish 19 evaluates games locally on your device via WebAssembly.
- **Local library:** Your Game History, Favorites, and settings stay in your browser.
- **No forced account:** Open the website and start analyzing immediately.

---

## ❓ FAQ

**Is KnightSight really unlimited?**  
Yes. Because analysis runs on your own device via WebAssembly, there are no daily review limits.

**Is KnightSight affiliated with Chess.com?**  
No. It is an independent personal project created for chess analysis and learning, with zero affiliation with Chess.com.

**How is accuracy calculated?**  
Accuracy and win-percentage estimates are based on open-source logistic proxy formulas (inspired by Lichess's published `Win%` / `Accuracy%` methodology), not any proprietary formula.

**Why does `SF19 · lite-multi` show in the corner?**  
That confirms your browser supports `SharedArrayBuffer` and is running multi-threaded Stockfish 19 Lite WASM for faster evaluations.

---

## ⚠️ Disclaimer

KnightSight is an independent educational and experimental project. It is **not official, affiliated with, endorsed by, sponsored by, or owned by Chess.com or the Stockfish project**. All trademarks, logos, and third-party rights remain the sole property of their respective owners.

---

## 🙏 Acknowledgements

- **[Stockfish 19](https://stockfishchess.org/)** (`nmrugg/stockfish.js`) — Chess engine (GPL-3.0)
- **[lichess-org/lila](https://github.com/lichess-org/lila)** — Open-source piece assets and published `Win%` / `Accuracy%` formulas
- **[chess.js](https://github.com/jhlywa/chess.js)** — Chess rules & move validation (BSD-2-Clause)
- **[React](https://react.dev/)**, **[Vite](https://vite.dev/)**, **[Tailwind CSS](https://tailwindcss.com/)**, and **[Lucide Icons](https://lucide.dev/)**

---

## 📄 Terms & License

Please use KnightSight strictly through the official website (**[chessanalyzer-nine.vercel.app](https://chessanalyzer-nine.vercel.app)**). Commercial resale, unauthorized redistribution, or harmful use is not permitted. See [LICENSE](LICENSE) for full terms and third-party attribution notices.LICENSE) for details. Third-party engines and open-source assets used by the web app remain under their respective licenses (including GPL-3.0 for Stockfish).
