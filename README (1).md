# ♟️ Chess Engine

A fully functional Chess Engine built in Python that follows official chess rules and can play against human players while making meaningful, strategic decisions.

---

## 📌 Project Overview

This project implements a chess engine with a graphical user interface using `pygame`. It features a complete game logic layer, AI opponent using the **Minimax algorithm with Alpha-Beta Pruning**, and has been benchmarked against Chess.com bots rated **1000–1200**, averaging **75% accuracy** over 20+ games.

---

## 🚀 Features

- ✅ **Full Rule Compliance** — Supports all official chess rules including castling, en passant, pawn promotion, and check/checkmate detection
- 🎨 **Pygame-Based UI** — Interactive board with:
  - Piece animations
  - Move highlighting
  - Real-time move logs
- 🤖 **AI Opponent** — Game AI implemented using:
  - `GameState` class for move validation
  - **Minimax algorithm** with **Alpha-Beta Pruning** for efficient decision-making
- 📊 **Tested & Benchmarked** — Played 20+ games vs Chess.com bots (1000–1200 rated), achieving ~75% win rate

---

## 🗂️ Project Structure

```
chess-engine/
│
├── chess_engine.ipynb       # Main notebook (logic, AI, demo)
├── README.md
│
├── src/
│   ├── main.py              # Entry point — launches the pygame UI
│   ├── game_state.py        # GameState class: board, rules, move validation
│   ├── ai.py                # Minimax + Alpha-Beta Pruning AI
│   ├── move.py              # Move representation and generation
│   └── constants.py         # Board dimensions, colors, piece values
│
├── assets/
│   └── pieces/              # Piece images (PNG, 80x80)
│       ├── wP.png, wR.png, wN.png, wB.png, wQ.png, wK.png
│       └── bP.png, bR.png, bN.png, bB.png, bQ.png, bK.png
│
└── requirements.txt
```

---

## 🧠 AI — How It Works

The AI uses the **Minimax algorithm** enhanced with **Alpha-Beta Pruning**:

1. **Minimax** recursively evaluates all possible future game states up to a fixed depth
2. The AI maximizes its own score while minimizing the opponent's score
3. **Alpha-Beta Pruning** cuts off branches that cannot affect the final decision, significantly improving speed

**Board Evaluation** is based on:
- Material count (piece values)
- Positional bonuses using piece-square tables
- Mobility (number of legal moves)

```
Depth = 3  →  ~500ms per move
Depth = 4  →  ~3-5s per move (recommended for stronger play)
```

---

## 🛠️ Installation

### Prerequisites

- Python 3.8+
- pip

### Steps

```bash
# Clone the repository
git clone https://github.com/yourusername/chess-engine.git
cd chess-engine

# Install dependencies
pip install -r requirements.txt

# Run the engine
python src/main.py
```

### Requirements

```
pygame==2.5.2
numpy==1.26.0
jupyter==1.0.0
```

---

## 🎮 How to Play

| Action | Control |
|---|---|
| Select piece | Left click |
| Move piece | Left click on target square |
| Undo move | `Z` key |
| Restart game | `R` key |
| Quit | Close window or `ESC` |

- **White** = Human player
- **Black** = AI opponent

---

## 📈 Performance Benchmarks

| Opponent Rating | Games Played | Wins | Losses | Draws | Accuracy |
|---|---|---|---|---|---|
| 1000 | 8 | 7 | 1 | 0 | 87.5% |
| 1100 | 7 | 5 | 2 | 0 | 71.4% |
| 1200 | 7 | 4 | 2 | 1 | 64.3% |
| **Overall** | **22** | **16** | **5** | **1** | **~75%** |

---

## 🔭 Future Improvements

- [ ] Increase search depth with iterative deepening
- [ ] Add opening book (standard openings database)
- [ ] Implement endgame tablebases
- [ ] Add difficulty levels (Easy / Medium / Hard)
- [ ] PvP mode (two human players)
- [ ] FEN/PGN import-export support

---

## 👤 Author

**Hitesh** — IIT Madras, BS Program

---

## 📄 License

This project is licensed under the MIT License.
