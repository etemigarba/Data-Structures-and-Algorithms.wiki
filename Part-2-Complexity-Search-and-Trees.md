# Part 2 — Complexity, Searching and Trees

Module 1 said "fast" and "slow" loosely. This module makes those words precise,
then builds structures that exploit the precision.

## Complexity

Complexity describes how work grows as the input grows. We count steps, not
seconds, because seconds depend on the machine and the mood of the operating
system.

Three rules turn a step count into a class:

1. count the steps as a formula;
2. keep only the fastest-growing term;
3. drop the constant multipliers.

So `3n² + 500n + 9000` is O(n²).

| Class | Doubling the input | Feels like |
|---|---|---|
| O(1) | no extra work | instant, whatever the size |
| O(log n) | one extra step | a million items in 20 steps |
| O(n) | twice the work | twice the data, twice the wait |
| O(n log n) | a bit over twice | the realistic best for sorting |
| O(n²) | four times the work | fine at 100, painful at 10,000 |
| O(2ⁿ) | the work squares | impossible past about 40 items |

Moving one row up this table beats any amount of tuning inside your current row.

**Space counts too**, including the call stack: recursion of depth n costs O(n)
memory even when no container is allocated.

### Verify rather than assert

```python
from dsa708.analysis.complexity import growth_ratios, classify

ratios = growth_ratios(lambda n: list(range(n)), my_function, [1000, 2000, 4000])
[classify(r) for r in ratios]
```

## Searching

| | Sequential | Binary |
|---|---|---|
| Pre-condition | none | sorted |
| Time | O(n) | O(log n) |
| 1,000,000 items | ~500,000 comparisons | 20 comparisons |
| Measured | 26.4 ms | 0.0018 ms |

Sequential search's one great virtue is flexibility: it works on anything.
Sorting first costs O(n log n), which is more than a single scan — only pay it
if you will search many times.

```python
from dsa708.searching.binary import binary_search_counting

index, comparisons = binary_search_counting(list(range(1_000_000)), 999_999)
# (999999, 20)
```

## Trees

Terminology first: **root**, **parent/child**, **leaf**, **subtree**,
**height** (longest root-to-leaf path), **depth**.

Height is the number that matters. Every tree operation costs one step per
level, so cost = height.

### Binary search trees

For every node: everything left is smaller, everything right is larger. Search
becomes a sequence of yes/no comparisons, each discarding a whole subtree.

The failure case is the important part:

```python
from dsa708.trees import BinarySearchTree

BinarySearchTree(range(1000)).height()     # 999 — a linked list in disguise
```

Sorted input is common, not exotic. That is why balanced trees exist.

### AVL

**The rule:** for every node, the two subtree heights differ by at most 1.
Broken rules are fixed immediately by rotation — a local rearrangement of three
nodes that preserves order and removes a level.

Four cases: left-left and right-right need one rotation; left-right and
right-left need two.

```python
from dsa708.trees import AVLTree

AVLTree(range(1023)).height()     # 9 — guaranteed under 1.44 log₂ n
```

### Red-black

Four colour rules: nodes are red or black; the root is black; a red node never
has a red child; every path from a node to its leaves passes the same number of
black nodes.

Together they force the longest path to be at most twice the shortest, so the
height stays under 2 log₂(n+1).

**AVL vs red-black:** AVL keeps a shorter tree, so reads are faster. Red-black
rebalances less, so writes are faster. Red-black is what the Linux scheduler,
Java's `TreeMap` and C++'s `std::map` actually use.

### n-ary trees and tries

An n-ary tree allows any number of children — file systems, org charts, the
DOM. A **trie** is an n-ary tree where each edge is one character, so a path
spells a word.

```python
from dsa708.trees import Trie

trie = Trie(["car", "cart", "cat", "dog"])
trie.words_with_prefix("ca")     # ['car', 'cart', 'cat']
```

The trie's remarkable property: lookup cost depends on the *key length*, not on
how many keys are stored. Ten words or ten million, a five-letter prefix takes
five steps.

## Hash tables

Instead of searching for where a key lives, calculate it. A hash function turns
the key into a slot number.

**Collisions are unavoidable** — more possible keys than slots. Two strategies:

| | Chaining | Open addressing |
|---|---|---|
| Method | each slot holds a list | probe on to the next free slot |
| Strength | degrades gently | one array: cache-friendly |
| Weakness | extra objects | clustering; deletion needs tombstones |

**Load factor** = items ÷ slots. Above about 0.75, collisions pile up, so the
table grows and every key is rehashed. That rare O(n) rebuild is why we say
*average* O(1).

Python's `dict` uses open addressing with a randomised probe sequence. The
randomisation is a security feature: without it, an attacker could craft
colliding keys and turn every lookup into O(n).

## Checkpoint questions

1. Why does `3n² + 500n` simplify to O(n²)?
2. What pre-condition does binary search need, and what happens without it?
3. Which single number decides the cost of searching a tree?
4. Why does a hash table keep spare empty slots instead of filling up?
5. You insert 1, 2, 3 … 1000 into a plain BST. What is the search cost now?
