<div align="center">

# KnightSight ♟️

### Unlimited Client-Side Chess Analysis & Game Review

Analyze as many games as you want — fast, private, and powered directly in your browser by **Stockfish 19**.

[[https://img.shields.io/badge/Live_Demo-Visit_KnightSight-2ea44f?style=for-the-badge]](https://chessanalyzer-nine.vercel.app)
[[https://img.shields.io/badge/Engine-Stockfish_19_WASM-blue?style=for-the-badge]](https://stockfishchess.org/)
[[https://img.shields.io/badge/License-MIT-yellow?style=for-the-badge]](LICENSE)

[**Live App**](https://chessanalyzer-nine.vercel.app) · [**Features**](#-feature-tour) · [**Privacy**](#-privacy) · [**FAQ**](#-faq) · [**Disclaimer**](#-disclaimer)

</div>

## ⚠️ Disclaimer

KnightSight is an independent educational and experimental project. It is **not official, affiliated with, endorsed by, sponsored by, or owned by Chess.com or the Stockfish project**. All rights to third-party game data, player names, avatars, images, trademarks, logos, and assets displayed in any preview or screenshot belong strictly to their respective owners.

---

<!-- Upload your own screenshots into a screenshots/ folder and uncomment these lines -->
<!-- [screenshots/overview.png] -->

## Table of Contents

- [Why KnightSight](#-why-knightsight)
- [Feature Tour](#-feature-tour)
- [How It Works](#-how-it-works)
- [Privacy](#-privacy)
- [FAQ](#-faq)
- [Disclaimer](#-disclaimer)
- [Acknowledgements](#-acknowledgements)
- [License](#-license)

---

## ✨ Why KnightSight

Most chess platforms limit how many games you can review per day. **KnightSight** puts a fast WebAssembly build of **Stockfish 19** directly inside your browser so you can review and analyze **unlimited games** with zero daily caps and no sign-up walls.

- **Unlimited Game Reviews** — Review as many games as you want, whenever you want.
- **Runs in Your Browser** — Stockfish 19 runs client-side via WebAssembly (no heavy server queues).
- **Clean, Modern Interface** — Built with React, TypeScript, Tailwind CSS, and crisp SVG piece sets.
- **Customizable Board & Pieces** — Switch board themes and piece sets (including custom drop-in SVGs).

---

## 🚀 Feature Tour

| Area | What you get |
| :--- | :--- |
| **Game Review** | Move-by-move analysis powered by **Stockfish 19** with evaluation and accuracy summaries |
| **Move Classification** | Open-source logistic `Win%` and `Accuracy%` evaluation curve proxy |
| **Client-Side Engine** | Lightweight **Stockfish 19 Lite WASM** builds for fast browser loading |
| **Visual Customization** | Multiple open-source SVG piece sets (`cburnett`, `merida`, `chessnut`, `kosal`) plus custom board/piece support |
| **Optional Local Engine** | Support for connecting a local native Stockfish bridge for extra depth |

<!-- Add more screenshots here! -->
<!-- | [screenshots/board.png] | [screenshots/review.png] | -->

---

## ⚙️ How It Works

1. Open [**chessanalyzer-nine.vercel.app**](https://chessanalyzer-nine.vercel.app) in any modern browser.
2. Import or paste your game.
3. Let **Stockfish 19** run right on your device to evaluate every move.
4. Step through mistakes, turning points, and accuracy scores — with no daily review limit.

---

## 🔒 Privacy

- **Client-side analysis:** Game evaluation runs locally in your browser using WebAssembly.
- **No paywalls or forced accounts:** Just open the web app and analyze.

---

## ❓ FAQ

**Is KnightSight free to use with unlimited reviews?**  
Yes — analysis runs directly in your browser using Stockfish 19.

**Is KnightSight affiliated with Chess.com?**  
No. KnightSight is an independent project and has no affiliation with Chess.com.

**How is accuracy calculated?**  
KnightSight uses Lichess's published open-source `Win%` logistic curve and `Accuracy%` proxy formulas rather than any proprietary formula.

**Does it work on mobile and desktop?**  
Yes, it runs in modern browsers supporting WebAssembly (best performance on desktop).

---

## ⚠️ Disclaimer

KnightSight is an independent web application created for personal chess analysis and learning. It is **not affiliated with, endorsed by, or sponsored by Chess.com or the Stockfish project**. All trademarks and game assets remain the property of their respective owners.

---

## 🙏 Acknowledgements

KnightSight builds on top of great open-source projects:

- **[Stockfish 19](https://stockfishchess.org/)** (`nmrugg/stockfish.js`) — Chess engine (GPL-3.0)
- **[lichess-org/lila](https://github.com/lichess-org/lila)** — Open-source SVG piece sets (`cburnett`, `merida`, `chessnut`, `kosal`) and published `Win%` / `Accuracy%` formulas
- **[chess.js](https://github.com/jhlywa/chess.js)** — Chess rules & move validation (BSD-2-Clause)
- **[React](https://react.dev/)**, **[Vite](https://vite.dev/)**, **[Tailwind CSS](https://tailwindcss.com/)**, and **[Lucide Icons](https://lucide.dev/)**

---

## 📄 License

Repository documentation and showcase materials are licensed under the **MIT License** — see [LICENSE](LICENSE) for details. Third-party engines and open-source assets used by the web app remain under their respective licenses (including GPL-3.0 for Stockfish).
