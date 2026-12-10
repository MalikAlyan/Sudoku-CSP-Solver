# Sudoku CSP Solver

A Sudoku solver that models the puzzle as a **Constraint Satisfaction Problem (CSP)** and solves it with backtracking search, arc consistency and smart variable ordering. Written in plain Python with no external libraries.

## How it works
Each of the 81 cells is a variable with the domain `1–9`. Every cell is constrained by its 20 peers (same row, column and 3×3 box).

| Technique | What it does |
|---|---|
| **Constraint propagation** | Assigning a value removes it from all peers; a cell left with one value is assigned automatically |
| **AC-3 (arc consistency)** | Removes values that have no consistent support in a neighbouring cell, before and during search |
| **MRV heuristic** | Always branches on the cell with the fewest remaining values, keeping the search tree small |
| **Forward checking + backtracking** | Tries values depth-first and undoes assignments as soon as a contradiction appears |

## Results
Measured with the included puzzles:

| Puzzle | Backtrack calls | Failures | Time |
|---|---|---|---|
| Easy | 1 | 0 | ~4 ms |
| Medium | 18 | 3 | ~25 ms |
| Hard | 18 | 0 | ~24 ms |
| Very hard | 10 | 0 | ~12 ms |

## Run it
```bash
python solver.py
```
The solver reads `easy.txt`, `medium.txt`, `hard.txt` and `veryhard.txt` (9 lines of 9 digits, `0` for empty cells) and prints each solved grid with its search statistics.

## Author
Alyan Riaz, BS Computer Science, FAST-NUCES
