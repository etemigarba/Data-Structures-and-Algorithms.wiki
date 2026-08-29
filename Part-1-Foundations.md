# Part 1 — Foundations

The containers everything else is built from, plus the craft that keeps code
honest: contracts and error handling.

## Abstract data type vs implementation

An **ADT** is a promise: what operations exist and what they guarantee. An
**implementation** is how the promise is kept, and therefore what each
operation costs.

```python
from dsa708.foundations.adt import StackADT
from dsa708.foundations.stacks import Stack

isinstance(Stack(), StackADT)     # True — structural, no inheritance needed
```

Design against the ADT so the code stays readable; choose the implementation so
it stays fast.

## Arrays

A block of memory holding equal-sized items. The address of item `i` is
`start + i × item_size`, which is arithmetic — hence O(1) access with no
searching. The price is that inserting in the middle shifts everything after it.

```python
from dsa708.foundations.arrays import DynamicArray, growth_trace

array = DynamicArray()
for i in range(100_000):
    array.append(i)
array.resizes        # 17, not 100,000
array.capacity       # 131,072
```

`growth_trace(n)` returns the capacity staircase, which is the evidence behind
"amortised O(1)": doubling makes the O(n) copy rare enough that the average
append is constant.

## Linked lists

A chain of nodes, each holding a value and the address of the next. Nodes may
sit anywhere in memory, so inserting rewrites two links and shifts nothing —
but reaching item 500 means walking through 499 others.

The doubly linked version adds a backward link, which is what makes O(1)
removal of a node you already hold possible. `LRUCache` shows why that matters:
a dictionary for O(1) lookup, a list for recency order, neither able to do the
job alone.

```python
from dsa708.foundations.linked_list import LRUCache

cache = LRUCache(2)
cache.put("a", 1); cache.put("b", 2)
cache.get("a")            # "a" is now most recent
cache.put("c", 3)         # evicts "b"
```

## Stacks

Last in, first out. Three operations, all O(1). Anything undone in reverse
order — brackets, function calls, undo, the browser back button — is a stack.

```python
from dsa708.foundations.stacks import first_unbalanced, evaluate_postfix

first_unbalanced("a[b(c]d)")     # 5 — where, not just whether
evaluate_postfix("3 4 + 2 *")    # 14.0
```

`first_unbalanced` returns the *index* rather than a boolean. That is the
difference between a checker and a diagnostic, and it is the lab exercise.

## Recursion

Two parts, both required: a **base case** that stops, and a **recursive case**
that moves towards it. Miss either and you get infinite recursion.

The cost that surprises people is space. Every call in progress holds a frame:

```python
from dsa708.foundations.recursion import trace_factorial, countdown_recursive

for line in trace_factorial(4):
    print(line)

countdown_recursive(100_000)     # RecursionError — depth is memory
```

Python performs no tail-call optimisation, so deep recursion must be rewritten
as a loop by hand. Recursion is for problems whose *structure* is recursive —
trees, divide and conquer, backtracking — not for counting.

## Methods

`Bag` demonstrates every method kind in one class: instance methods, an
alternative constructor (`@classmethod`), a helper that needs no state
(`@staticmethod`), a computed attribute (`@property`), and the dunder methods
that make a custom class work with `len()`, `in` and `for`.

```python
from dsa708.foundations.methods import Bag

bag = Bag.from_text("to be or not to be")
bag.count("to"), bag.size, len(bag)     # (2, 6, 4)
```

Note the deliberate asymmetry: `len()` counts distinct items (matching `set`),
`size` counts duplicates. Documenting which is which *is* the exercise.

## Contracts

| Term | Meaning | Whose job |
|---|---|---|
| Pre-condition | true before the call | the caller's |
| Post-condition | true after it returns | the method's |
| Invariant | true before and after, always | the structure's |

```python
from dsa708.foundations.contracts import require, ensure, is_sorted
```

Binary search is the canonical example: its pre-condition (sorted input) costs
O(n) to verify, more than the O(log n) search it guards. So it is *stated* and
owned by the caller, not enforced.

## Error handling

Distinguish **expected failures** (an empty queue, a missing file — handle
them) from **bugs** (a broken invariant — let them crash so you can fix them).

```python
from dsa708.errors import DSA708Error, StackEmptyError

try:
    stack.pop()
except StackEmptyError:
    ...              # a real recovery
```

`StackEmptyError` subclasses both `DSA708Error` and `IndexError`, so callers can
catch the package's family without catching unrelated errors, while existing
`except IndexError` code keeps working.

Raising beats returning `None`: a sentinel hides the bug until it surfaces
somewhere unrelated.

## Checkpoint questions

1. Why is reading position 500 instant in an array but slow in a linked list?
2. Name two stacks you used today without noticing.
3. A recursive function runs forever. What is the first thing you check?
4. Who is responsible for a pre-condition?
5. Why is returning `None` instead of raising usually a mistake?
