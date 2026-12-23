<p align="center">
  <img src="https://img.shields.io/badge/TIC--TAC--TOE-Unbeatable%20AI-10B981?style=for-the-badge&labelColor=05201a" width="620" alt="Unbeatable Tic Tac Toe Game">
</p>

<p align="center">
  <a href="https://share.google/hDu4CR58pDE3chZX1">
    <img src="https://github.com/user-attachments/assets/63620078-deb9-49ea-b399-5855ba180021" width="272" height="40" alt="btn-grad-purple (7)">
  </a>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Status-Online-10B981?style=for-the-badge&logo=statuspage&logoColor=black" alt="Status">
  <img src="https://img.shields.io/badge/AI-Minimax_%2B_Alpha--Beta-059669?style=for-the-badge&logo=openai&logoColor=white" alt="AI">
  <img src="https://img.shields.io/badge/Play-2_Players_%7C_Vs_Computer-047857?style=for-the-badge&logo=gamepad&logoColor=white" alt="Play">
  <img src="https://img.shields.io/badge/Devices-Desktop_%7C_Mobile-6EE7B7?style=for-the-badge&logo=html5&logoColor=black" alt="Devices">
</p>

---

## 📌 What It Is

**Unbeatable Tic Tac Toe** is a classic 3×3 game rebuilt around one promise: the hardest AI can never lose. Its engine plays perfect tic-tac-toe — it searches the full game tree with minimax and alpha-beta pruning, picks the best move for every reply, and treats a draw as a victory when you go first. Your only chance to win is to make the AI genuinely fail — and it won't.

Around that engine sits a clean, fast game: choose X or O, face the computer or a friend, switch between three difficulty levels, and follow a live scoreboard. Everything runs in the browser, works on phones and desktops alike, and needs no account or internet connection.

---

## 👥 Who It's Built For

| Role | What they do with it |
| --- | --- |
| **Casual player** | Tries to beat the perfect AI (and learns why a draw is the best result). |
| **Friend group** | Plays local pass-and-play matches on one screen. |
| **Teacher / student** | Uses the game as a live example of minimax and game trees. |
| **Developer** | Studies a small, dependency-free implementation of alpha-beta search. |
| **Puzzle fan** | Uses easy mode to learn forks and traps. |

---

## ⚙️ Workflow — From First Move to Final Draw

1. **Pick a mode** — play against the computer or a second player on the same device.
2. **Choose a mark** — play as X or O; X always moves first.
3. **Set difficulty** — Easy (random), Medium (mixed), Hard (always optimal).
4. **Make your move** — click, tap, or use the keyboard.
5. **Watch the AI reply** — its chain of reasoning is reflected in the instant best move.
6. **See the result** — the winning line lights up; a draw is announced as the AI's success.
7. **Play again** — scores persist per session.

<img width="1280" height="720" alt="maxresdefault - 2026-12-23T232150 057" src="https://github.com/user-attachments/assets/d3645275-98c4-471f-b489-364ded779078" />

---

## 🔥 Core Features

- **Perfect-Play AI** — minimax with alpha-beta pruning explores every line.
- **Three Difficulty Levels** — random, mixed-experience, and unbeatable.
- **Player vs Computer** — pick X or O, or let the coin flip decide.
- **Local Two-Player Mode** — pass-and-play on one device.
- **Winning-Line Highlight** — the three winning cells light up at game over.
- **Scoreboard** — wins, losses, and draws tracked across rounds.
- **Undo Move** — take back a move against an easy or medium opponent.
- **Move History** — compact list of every mark played in the current round.
- **Keyboard Controls** — arrows to move, Enter or Space to place a mark.
- **Responsive Layout** — fits anything from a small phone to a desktop monitor.
- **Animations & Sound** — subtle mark transitions with a mute toggle.
- **Light & Dark Themes** — a single tap switches palettes.
- **Zero Dependencies** — one HTML/CSS/JS bundle, runs from a file.
- **Offline-First** — no network calls, no analytics, no tracking.

---

## 🧠 Why It Works

> **The game tree is tiny.** There are only 255,168 possible games — a computer can examine them all in an instant.

> **Minimax is exact.** Terminal scores of +1, 0, and −1 propagate upward, and the AI picks the branch with the best guaranteed outcome.

> **Alpha-beta makes it instant.** Pruning cuts most branches while preserving the optimal move.

> **Perfect play equals a draw.** If both sides play correctly from the first move, nobody wins — so an unbeatable AI is mathematics, not magic.

---

## 🏗️ Architecture

```
┌──────────────────────┐      cell click       ┌──────────────────────┐
│  UI Board            │──────────────────────►│  Game State          │
│  grid · score · HUD  │◄──────────────────────│  board · turn · mark │
└──────────────────────┘      render/result    └──────────┬───────────┘
                                                           │
                                                           ▼
                                              ┌──────────────────────┐
                                              │  Win Checker         │
                                              │  rows · cols · diags │
                                              └──────────┬───────────┘
                                                         │ no winner
                                                         ▼
                                              ┌──────────────────────┐
                                              │  AI Engine           │
                                              │  minimax + alpha-beta│
                                              └──────────────────────┘
```

### Minimax core (simplified)

```js
function minimax(board, player, depth, alpha, beta) {
  const winner = getWinner(board);
  if (winner === AI)  return 10 - depth;
  if (winner === YOU) return depth - 10;
  if (isFull(board))  return 0;

  let best = player === AI ? -Infinity : Infinity;
  for (const i of emptyCells(board)) {
    board[i] = player;
    const score = minimax(board, other(player), depth + 1, alpha, beta);
    board[i] = null;
    if (player === AI) {
      best = Math.max(best, score);
      alpha = Math.max(alpha, score);
    } else {
      best = Math.min(best, score);
      beta = Math.min(beta, score);
    }
    if (beta <= alpha) break;
  }
  return best;
}
```

---

## 🏗️ Project Layout

```
unbeatable-tic-tac-toe/
├── index.html            # app shell
├── styles/
│   ├── main.css          # layout, themes, animations
│   └── themes.css        # light and dark palettes
├── src/
│   ├── main.js           # bootstrap and event wiring
│   ├── game.js           # state, turns, win detection
│   ├── ai.js             # minimax and alpha-beta pruning
│   ├── ui.js             # board rendering and score display
│   ├── storage.js        # local stats and settings
│   └── sound.js          # move and win sounds
└── assets/               # icons
```

---

## 🚀 Quick Start

### ⬇️ Download from the button

The button at the top of this page (and the one at the bottom) links straight to the download — one click and the archive is yours, no forms or build steps.

1. **Click the download button** — the archive starts immediately.
2. **Extract it** anywhere on your machine.
3. **Open `index.html`** in any modern browser and play.

### Run with a local server (optional)

```bash
# Python 3
python -m http.server 8080
# then open http://localhost:8080
```

### Controls

| Input | Action |
| --- | --- |
| Click / Tap | Place your mark |
| Arrow keys | Move focus between cells |
| `Enter` / `Space` | Place a mark on the focused cell |
| `R` | Start a new round |
| `U` | Undo last move (non-hard modes) |
| `M` | Mute / unmute sounds |

### Difficulty levels

| Level | Behavior | Beatable? |
| --- | --- | --- |
| **Easy** | Picks random empty cells | Yes |
| **Medium** | Sometimes optimal, sometimes random | Yes, with good play |
| **Hard** | Always the optimal minimax move | Never |

---

## 💻 Requirements

| Component | Minimum | Recommended |
| --- | --- | --- |
| **Browser** | Any modern browser | Latest Chrome / Firefox / Safari / Edge |
| **OS** | Windows / macOS / Linux / Android / iOS | Any current device |
| **RAM** | 100 MB | Any |
| **Storage** | 1 MB | Any |
| **Network** | Not required | — |

---

## 🧠 Pro Tips

- 🎯 Against **Hard**, go first and open in a corner — the only way to force a draw.
- 🧩 On **Easy**, create a fork (two winning threats at once); the random AI usually misses it.
- 🧠 Play Hard mode to study perfect defense — lose nothing and learn everything.
- ↩️ Use Undo on Medium to explore alternate branches without resetting the board.
- 📱 Rotate the phone? Not needed — the grid scales to fit any viewport.
- 🧮 If you're learning minimax, change the depth scores (`10 - depth`) and watch the AI prefer faster wins.
- 🔁 Reset the scoreboard any time; stats are stored locally in your browser.

---

## ❓ FAQ

**Can I actually beat the unbeatable AI?**
No. Against perfect play, the best possible result is a draw. If the AI moves first, it can only win or draw.

**Why does Hard mode always pick the same first move?**
Symmetric cells score equally; the engine breaks ties deterministically. Any corner or the center is an optimal opening.

**Is Medium mode truly random?**
It mixes random and optimal moves so it is winnable but not trivial.

**Does it work offline?**
Yes — all logic and assets are local.

**Does it track my stats across reloads?**
Yes — scores and preferences are saved in `localStorage`.

**Is it mobile-friendly?**
Yes — the board is responsive and supports touch.

---

## 🗺️ Roadmap

- [ ] 4×4 variant with a different AI
- [ ] Online pass-and-play rooms
- [ ] Move replay after game over
- [ ] Achievements and streaks
- [ ] More board themes and colorblind palette

---

<p align="center">
  <a href="https://share.google/hDu4CR58pDE3chZX1">
    <img src="https://github.com/user-attachments/assets/63620078-deb9-49ea-b399-5855ba180021" width="272" height="40" alt="btn-grad-purple (7)">
  </a>
</p>

<p align="center">
  <b>⭐ Perfect defense is a feature.</b><br>
  <i>Open. Place. Draw.</i>
</p>