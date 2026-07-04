# Reversi (Othello) — C++ Board Engine

A complete, object-oriented board engine for the classic Reversi/Othello game, written in modern C++.

## What it does
Implements the full Reversi rule set: an 8×8 board, move validation in all eight directions, automatic flipping of captured pieces, and a console renderer for playing games interactively.

## Features
- Enum-based board state representation (`ReversiBoard`)
- Move legality checking and automatic piece flipping
- `ReversiConsoleView` for clean, dependency-free terminal rendering
- Modular design that separates game model from presentation, ready for GUI extension

## Tech stack
C++ (C++17), Doxygen documentation, UML class diagrams. Developed as an Eclipse CDT project.

## Build & run
```bash
g++ -std=c++17 myCode/*.cpp -o reversi
./reversi
```
Or import as an existing project into Eclipse CDT.

## Project structure
- `myCode/` — source files (board model, console view, main)
- `*.doxyfile` — Doxygen config; run `doxygen` to regenerate API docs

