# ROBDD-Based Boolean Equivalence Checker

A Qt/C++ desktop application that determines whether two Boolean functions are logically equivalent by constructing and comparing their **Ordered Reduced Binary Decision Diagrams (ROBDDs)**. Built for the CSE312 Electronic Design Automation course at Ain Shams University.

The tool takes two Boolean functions as input, parses them, builds each function's ROBDD via Shannon expansion, renders both diagrams visually, and reports whether the two functions are equivalent.

## Team

| Name | ID |
|------|----|
| Youssef Moustafa Elsayed | 22P0047 |
| Mohamed Yasser Khallaf | 22P0245 |
| Nour El-deen Ahmed Ali Rehab | 22P0040 |
| Ibrahim Shaker Hammad | 22P0050 |
| Mostafa Fouad Ahmed | 22P0077 |
| Abdelrahman Mostafa | 22P0053 |
| Ahmed Abbady Mohamed | 22P0308 |

## Features

- **Boolean Function Parser** — interprets user-entered Boolean expressions and variable inputs.
- **ROBDD Constructor** — builds a reduced, ordered binary decision diagram from each function via Shannon expansion, with node deduplication/simplification.
- **ROBDD Comparator** — checks structural/logical equivalence between the two constructed diagrams.
- **Graphical Output** — generates a `.dot` file for each ROBDD and renders it to PNG via Graphviz, so users can visually inspect both diagrams alongside the equivalence result.
- Simple Qt Widgets GUI (`mainwindow.ui`) for entering functions and viewing results.

## Project Structure

```
.
├── src/
│   ├── main.cpp            # Application entry point
│   ├── mainwindow.cpp       # Core logic: parsing, ROBDD construction, comparison, DOT/PNG generation
│   ├── mainwindow.h
│   └── mainwindow.ui        # Qt Designer UI layout
├── CMakeLists.txt
├── examples/
│   ├── robdd1.png            # Sample rendered ROBDD for function 1
│   ├── robdd1.dot
│   ├── robdd2.png            # Sample rendered ROBDD for function 2
│   └── robdd2.dot
└── docs/
    └── Team20_EDA_project2.pdf   # Full project report
```

> **Note:** Build artifacts (`.exe`), the Qt runtime DLL bundle, and other deployment files are intentionally excluded from this repo — they're generated automatically when you build the project (see below), not part of the source.

## Prerequisites

- A C++17-capable compiler (e.g. MinGW, MSVC, GCC)
- **Qt 6** (or Qt 5) with the **Widgets** module, and CMake ≥ 3.16
- **Graphviz** — required at runtime to render ROBDDs to PNG (the app calls `dot` as an external process)
  Download: https://graphviz.org/download/
  Make sure `dot` is available on your system `PATH`.

## Building

```bash
mkdir build && cd build
cmake ..
cmake --build .
```

Or open `CMakeLists.txt` directly in Qt Creator and build from there.

## Usage

1. Launch the application.
2. Enter the first Boolean function and its input variables.
3. Enter the second Boolean function and its input variables.
4. Run the comparison — the app will:
   - Construct each function's ROBDD.
   - Save `.dot` files and render them to `.png` via Graphviz.
   - Display whether the two functions are **equivalent** or **not equivalent**.

## Documentation

Full write-up — including the algorithm design, ROBDD construction approach, and results — is available in [`docs/Team20_EDA_project2.pdf`](./docs/Team20_EDA_project2.pdf).
