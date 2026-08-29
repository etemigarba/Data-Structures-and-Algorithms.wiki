# Contributing

The short version: **fork it, change it, teach from it.** No permission needed,
no contributor agreement, no attribution beyond the MIT notice.

Everything below applies only if you want a change merged into this repository.

## Before opening a pull request

```bash
pip install -e ".[dev]"
pytest -q                 # must pass
ruff check .              # must be clean
python -m dsa708.bench    # if you touched anything performance-related
```

## What a contribution needs

### 1. A docstring stating four things

```python
def binary_search(data, target):
    """Return an index holding ``target``, else -1.

    Pre : ``data`` is sorted ascending.
    Post: returns -1, or ``i`` with ``data[i] == target``.
    Time : O(log n). Space: O(1).
    """
```

Purpose, pre-conditions, post-conditions, complexity. This is not optional —
the docstrings are the course content.

### 2. Tests covering the edges

Empty, one element, duplicates, already sorted, reverse sorted. Every existing
module does this; follow the pattern in `tests/test_part3.py`.

Doctest examples in a docstring are executed by `tests/test_doctests.py`, so a
stale example fails the build. That is deliberate.

### 3. No new dependencies

Unless you can argue that the standard library genuinely cannot do it. So far
nothing has needed one.

### 4. An entry in the slide-to-code map

If your change relates to slide content, add or update the row in
`docs/slide-to-code-map.md`. If it deliberately differs from a slide, record
the deviation and why.

## Reporting a slide error

Three have already been found and corrected (see [[FAQ]]). If you find another:

1. run the slide code exactly as printed;
2. compute the expected answer independently — by hand, by brute force, or with
   a different library;
3. open an issue showing both.

Independent verification is what makes it a report rather than an opinion. The
existing corrections each came with a brute-force cross-check, and the tests
still carry those checks.

## Style

- Line length 100.
- `ruff check` enforces the rest; the configuration is in `pyproject.toml`.
- Two lint rules are switched off on purpose, with reasons written next to
  them: `UP033` and `UP046`, both because the code students read here should
  match the code they were shown on the slides.
- Formatting is not enforced. `ruff format` will reflow deliberately aligned
  trace comments, so it is left to the author's judgement.

## What will not be merged

- Placeholder or `TODO` code
- A benchmark figure that was not actually run
- A lint suppression without an inline reason
- A test skipped to hide a failure
- Prose copied verbatim from the slide decks in bulk

## Licensing your contribution

By opening a pull request you agree it is released under the MIT licence, the
same as everything else here. There is nothing to sign.
