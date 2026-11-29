# Python Syntax Workbooks (Reps → Solve → Refactor)

A personal Python learning resource built around typing practice, problem solving and refactoring. This repository contains starter exercises and tests, not completed solutions or proof of independent programming proficiency.

## Learning method

1. **Reps:** practice typing the supplied pattern.
2. **Solve:** implement a function from a written prompt.
3. **Refactor:** improve readability without changing behavior.

The current repository contains the starter files and tests for Workbook 1, Lesson 1. Functions marked `TODO` and `pass` are intentionally unfinished. Tests may fail until exercises are completed; a green test alone does not establish independent competence.

## Setup (Windows / PowerShell)

Run from the repository root with Python 3.11 or newer:

```powershell
python -m venv .venv
.\.venv\Scripts\Activate.ps1
python -m pip install -r requirements.txt
python -m pytest -q
```

To focus on one lesson page:

```powershell
python -m pytest workbooks/wb01_foundations/tests/test_wb01_l01_p1_reps.py -q
```

Use the supplied worksheet in `workbooks/wb01_foundations/lesson01/assignments/` and disable AI inline suggestions during independent practice if appropriate. Keep completed practice work separate from starter exercises. Do not commit credentials or private learning assessments.

## Status

Learning resource in development. The starter exercises have not been presented as finished engineering projects. Test execution has not been verified as part of this documentation update.
