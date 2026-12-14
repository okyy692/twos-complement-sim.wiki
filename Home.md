# Two's Complement Interactive Binary Visualizer

## Overview
This project is an Introduction to Computer Science assignment that visualizes how a signed decimal integer is converted into its **two's complement** binary representation. It supports **4 / 8 / 16-bit** widths, walks through *value -> sign-magnitude -> ones' complement -> two's complement*, and highlights the **sign bit** in red on a bit-block canvas. One-click full conversion, step-by-step demonstration, and overflow warnings are provided.

## How two's complement works
- **Positive number:** sign bit is `0`; the magnitude is written directly. The two's complement equals the sign-magnitude representation.
- **Negative number:** sign bit is `1`; flip every magnitude bit to obtain the ones' complement, then add `1` to obtain the two's complement.
- **Minimum negative value:** in 8-bit mode, `-128` has the two's complement `10000000`; there is no corresponding positive sign-magnitude value.

## Getting started
- Python 3.8 or later; standard library **tkinter** only, no third-party packages.
- Run the application:

```bash
python twos_complement_sim.py
```

- Run the automated test suite:

```bash
python test_cases.py
```

## Examples
- `-13` in 8-bit: sign-magnitude `10001101` -> ones' complement `11110010` -> two's complement `11110011`.
- `-128` in 8-bit: two's complement `10000000`.
- An out-of-range value (e.g. `128` in 8-bit) raises a red overflow warning in the log area.

## Project structure
- `twos_complement_core.py` — core conversion logic: range check, sign-magnitude / ones' / two's complement, step descriptions.
- `twos_complement_sim.py` — Tkinter GUI: layout, event handlers, bit-block rendering.
- `test_cases.py` — automated test cases for the core logic.
- `Project_Requirements_and_Design.md` — requirements and design document.
- `AI_Prompts_Log.md` — AI-assisted programming (Vibe Coding) log.
- `demo_notes.md` — demo cases, script notes and integration record.

## Resources
- See the repository README for the application screenshot and the conversion flow diagram.
- The full contributor list and roles are listed in the README contributor table.
