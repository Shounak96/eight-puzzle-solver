# Eight Puzzle Solver (Java)

A Java-based implementation of the classic **8-Puzzle problem**, solved using heuristic search techniques. This project demonstrates state-space search, heuristic evaluation, and object-oriented design for solving combinatorial problems.

---

## Problem Overview

The 8-Puzzle is a sliding tile puzzle consisting of:
- A 3×3 grid
- Tiles numbered 1–8
- One empty space

The objective is to transform an initial configuration into a goal state using the minimum number of valid moves.

---

## Features Implemented

- State-space representation of the puzzle
- Move generation and validation
- Heuristic-based search strategy
- Priority ordering of states using comparators
- Modular and extensible object-oriented design
- Input parsing from file
- Solution path generation

---

## Algorithms & Concepts Used

- Heuristic search
- State expansion
- Priority-based state ordering
- Custom comparator for evaluating puzzle states
- Search termination and goal detection

---

## Project Structure

```text
src/
└── edu/iastate/cs472/proj1/
    ├── EightPuzzle.java        # Entry point
    ├── PuzzleSolver.java       # Core solving logic
    ├── Heuristic.java          # Heuristic evaluation
    ├── State.java              # Puzzle state representation
    ├── Move.java               # Move abstraction
    ├── OrderedStateList.java   # Priority-based state storage
    ├── StateComparator.java    # Comparator for heuristics
    └── 8Puzzle.txt             # Sample input configuration


To compile and run use following commands:

From the `src` directory:
javac edu\iastate\cs472\proj1\*.java

java edu.iastate.cs472.proj1.PuzzleSolver ..\8Puzzle.txt