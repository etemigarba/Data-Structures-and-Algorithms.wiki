# Getting Started

## Requirements

**Python 3.12 or newer.** Nothing else. There are no runtime dependencies —
the whole library is built on the standard library.

```bash
python3 --version     # must report 3.12 or higher
```

## Install

```bash
git clone https://github.com/etemigarba/dsa708-python.git
cd dsa708-python
python3 -m venv .venv
source .venv/bin/activate        # Windows: .venv\Scripts\activate
pip install -e ".[dev]"
```

The `[dev]` extra adds `pytest`, `ruff` and `hypothesis`. Without it,
`pip install -e .` still gives you the full library.

## Confirm it works

```bash
pytest -q              # 338 passed
ruff check .           # All checks passed!
python -m dsa708 map   # lists 13 towns
```

## Five minutes of exploring

```python
from dsa708.foundations.stacks import first_unbalanced
from dsa708.sorting import radix_sort
from dsa708.trees import AVLTree, BinarySearchTree
from dsa708.algorithms import lcs

first_unbalanced("a[b(c]d)")     # 5 — the index, not just "False"
radix_sort([170, 45, 75, 90, 24, 2])
# [2, 24, 45, 75, 90, 170]

BinarySearchTree(range(1000)).height()   # 999 — the degenerate case
AVLTree(range(1000)).height()            # 9

lcs("AGGTAB", "GXTXAYB")         # 'GTAB'
```

## Measure, do not trust

Every complexity claim in this repository can be checked on your own machine:

```bash
python -m dsa708.bench            # everything, about 15 seconds
python -m dsa708.bench sorting    # one section
```

Sections: `structures`, `searching`, `trees`, `sorting`, `fibonacci`.

Four results should be identical on any machine, because they are properties of
the algorithms rather than the hardware:

| Result | Value |
|---|---|
| Resizes for 100,000 appends | 17 |
| Comparisons to binary-search 1,000,000 items | 20 |
| AVL height after 10,000 sorted inserts | 13 |
| Naive `fib(30)` calls | 2,692,537 |

If any of those differ for you, something is genuinely wrong.

## Suggested reading order

1. `src/dsa708/foundations/` — the containers everything else is built on
2. `src/dsa708/analysis/` — the vocabulary for comparing them
3. `src/dsa708/searching/`, `trees/`, `hashing/`
4. `src/dsa708/queues/`, `sorting/`, `algorithms/`
5. `src/dsa708/capstone/` — all of it, working together

Read the docstrings as you go. They are the course content, not decoration.

## Troubleshooting

| Symptom | Fix |
|---|---|
| `ModuleNotFoundError: dsa708` | `pip install -e .` from the repository root |
| `SyntaxError` on import | You are on Python 3.11 or older |
| `pytest: command not found` | `pip install -e ".[dev]"` |
| Benchmarks slower than documented | Shared CPU; compare ratios, not absolutes |
