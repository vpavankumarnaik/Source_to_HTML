# Source to HTML Converter

# 📌 Project Description

A C-based Source to HTML Converter that reads C source code and generates a formatted HTML file with syntax highlighting.

This project implements a simplified lexical analysis phase of a compiler by scanning input character-by-character and classifying tokens.

# 🧠 Objective

To understand how:

Lexical analyzers tokenize source code

Syntax highlighting engines work

File processing is handled in C

State-based parsing logic is implemented

# 🛠 Tech Stack

C Programming

Standard File I/O

String handling

Character-level parsing

# 📂 File Structure
src/
 ├── main.c      → Entry point
 ├── source.c    → Tokenization and conversion logic
 └── header.h    → Function declarations and definitions

# 🔎 Features

✔ Keyword detection
✔ Identifier recognition
✔ String literal handling
✔ Numeric constant detection
✔ Operator identification
✔ Single-line and multi-line comment handling
✔ Preprocessor directive recognition
✔ HTML formatted output generation

# ⚙ How It Works

Opens input C file.

Reads character-by-character.

Identifies token boundaries.

Classifies tokens.

Wraps tokens with HTML styling.

Writes formatted output to .html file.

# ▶ Compilation & Execution

From root directory:

gcc main.c source.c header.h
./a.out filename.c
