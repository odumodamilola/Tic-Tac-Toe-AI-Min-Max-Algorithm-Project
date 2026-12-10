# Tic-Tac-Toe AI (Minimax with Alpha-Beta Pruning)

An optimal Tic-Tac-Toe AI implemented in Python using the **Minimax** adversarial search algorithm with **alpha-beta pruning**, paired with a Pygame graphical interface.

## Overview

The project separates game logic and optimal decision-making from the user interface:

- **`tictactoe.py`** — Defines the board representation (`X`, `O`, `EMPTY`) and implements all game state transitions, win/terminal detection, utility evaluation, and optimal move selection via Minimax.
- **`runner.py`** — Provides the Pygame GUI allowing a player to play as `X` or `O` against the AI.
- **`requirements.txt`** — Lists the Python package dependency (`pygame`).
- **`OpenSans-Regular.ttf`** — Font asset used by the Pygame interface.

## Implemented Functions (`tictactoe.py`)

| Function | Description |
| --- | --- |
| `initial_state()` | Returns the starting 3×3 board filled with `EMPTY` (`None`). |
| `player(board)` | Determines whose turn it is (`X` moves first and players alternate). |
| `actions(board)` | Returns a `set` of all available `(i, j)` cell coordinates on the board. |
| `result(board, action)` | Validates `action` and returns a deep-copied board with the move applied, leaving the original board unmodified. Raises `ValueError` on invalid or occupied moves. |
| `winner(board)` | Returns `X` or `O` if a player has three in a row horizontally, vertically, or diagonally; otherwise `None`. |
| `terminal(board)` | Returns `True` if a player has won or all cells are filled; otherwise `False`. |
| `utility(board)` | Returns `1` if `X` has won, `-1` if `O` has won, and `0` for a tie. |
| `minimax(board)` | Returns the optimal `(i, j)` action for the current player using Minimax with alpha-beta pruning (`_max_value` / `_min_value`), or `None` if the board is terminal. |

## Setup & Usage

1. **Navigate to the project directory:**
   ```bash
   cd tictactoe
   ```

2. **Install dependencies:**
   ```bash
   python -m pip install -r requirements.txt
   ```

3. **Run the game:**
   ```bash
   python runner.py
   ```

4. **Play:** Choose **Play as X** (first move) or **Play as O** (second move). Since Tic-Tac-Toe is a solved zero-sum game and the AI plays optimally, the best achievable outcome against the AI is a tie.
