# Course Structure

DSA708 is a two-unit postgraduate course. It runs in three modules, each ending
in a lab checkpoint, followed by a capstone project.

## The framing

Every problem in the course is two questions:

1. **How do I arrange the data?** — that is a *data structure*.
2. **What steps do I run on it?** — that is an *algorithm*.

They are not independent. Binary search needs a sorted array; Dijkstra needs a
priority queue; autocomplete needs a trie. Pick the wrong structure and the good
algorithm becomes impossible.

## Module 1 — Foundations

*Arrays, lists, stacks, recursion, methods, contracts, error handling.*

| Topic | Module | Key idea |
|---|---|---|
| ADT vs implementation | `foundations/adt.py` | The promise is separate from the price |
| Arrays | `foundations/arrays.py` | Constant-time access is arithmetic, not searching |
| Dynamic arrays | `foundations/arrays.py` | Doubling makes copies rare: amortised O(1) |
| Linked lists | `foundations/linked_list.py` | Cheap to change, expensive to find |
| Stacks | `foundations/stacks.py` | Anything undone in reverse order is a stack |
| Recursion | `foundations/recursion.py` | Depth is memory, even with no container |
| Methods | `foundations/methods.py` | The interface a structure exposes |
| Contracts | `foundations/contracts.py` | Who is responsible when something breaks |
| Error handling | `errors.py` | Fail early, fail loudly, say what happened |

**Checkpoint:** `tests/test_foundations.py`.

## Module 2 — Complexity, Searching and Trees

*The exact language for "fast" and "slow", then structures that exploit it.*

| Topic | Module | Key idea |
|---|---|---|
| Complexity | `analysis/` | Count work, not seconds |
| Sequential search | `searching/sequential.py` | O(n), but no pre-condition at all |
| Binary search | `searching/binary.py` | 20 steps for a million items |
| BST | `trees/bst.py` | Only as good as its height |
| AVL | `trees/avl.py` | Strict balance: fast reads |
| Red-black | `trees/red_black.py` | Loose balance: fast writes |
| n-ary trees, tries | `trees/nary.py`, `trees/trie.py` | Lookup independent of collection size |
| Hash tables | `hashing/hash_table.py` | Calculate the address instead of searching |

**Checkpoint:** `tests/test_part2.py`.

## Module 3 — Queues, Sorting and Algorithms

*Spending the complexity vocabulary on real decisions.*

| Topic | Module | Key idea |
|---|---|---|
| Queues | `queues/fifo.py` | One choice apart from a stack |
| Priority queues | `queues/priority_queue.py` | The ADT, not the implementation |
| Heaps | `queues/heap.py` | A tree with no pointers |
| Quadratic sorts | `sorting/quadratic.py` | What O(n²) actually feels like |
| Heap sort | `sorting/heap_sort.py` | No bad input exists |
| Quick sort | `sorting/quick_sort.py` | A gamble that almost always pays |
| Bin, radix | `sorting/bin_sort.py`, `radix_sort.py` | Stop comparing, start counting |
| Dynamic programming | `algorithms/` | Never solve the same sub-problem twice |

**Checkpoint:** `tests/test_part3.py`.

## Capstone

A route-planning engine built from the structures above — see
**[[Capstone Guide]]**.

## Assessment weighting

| Component | Weight |
|---|---|
| Labs and checkpoints | 20% |
| Written tests | 20% |
| Algorithm report | 20% |
| Capstone project | 40% |

## What is assessed, in practice

Three things, in every component:

1. **Trace an algorithm by hand.** If you cannot follow it on paper, you do not
   understand it yet.
2. **State a complexity and justify it.** "O(n log n) because…" — the *because*
   carries the marks.
3. **Defend one structure over another.** For each structure you used, what
   would have broken had you chosen the obvious alternative?
