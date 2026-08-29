# Part 3 — Queues, Sorting and Algorithms

Where the complexity vocabulary from Module 2 gets spent on real decisions.

## Queues

First in, first out. A stack and a queue differ in exactly one way — which end
you remove from — and everything else follows.

```python
from dsa708.queues import Queue, CircularQueue

queue = Queue("abc")
queue.dequeue()                 # 'a'

ring = CircularQueue(3)         # fixed capacity, nothing ever shifts
```

`CircularQueue` never allocates after construction: the front index wraps
around instead. That is the structure inside ring buffers, device drivers and
audio pipelines, where a predictable memory footprint beats unbounded growth.

## Priority queues

Served by importance, not arrival. **The priority queue is the ADT; the heap is
the implementation.** Keeping those separate is the point.

```python
from dsa708.queues import PriorityQueue

pq = PriorityQueue()
pq.push("write report", 3)
pq.push("fix outage", 1)
pq.pop()                        # 'fix outage'
```

The tie-breaking counter inside is not decoration. Without it, two entries of
equal priority fall through to comparing the payloads, which raises `TypeError`
the moment the payloads are not orderable.

## Heaps

Two properties. **Shape:** the tree is complete, so its height is always
⌊log₂ n⌋ and no rebalancing code is ever needed. **Order:** every parent is no
larger than its children, so the minimum is always on top.

Because the tree is complete, the links can be arithmetic instead of pointers:

```
parent(i) = (i - 1) // 2      left(i) = 2i + 1      right(i) = 2i + 2
```

```python
from dsa708.queues import BinaryHeap, heapify

heap = BinaryHeap([5, 3, 8, 1])
heap.peek()          # 1 — O(1)
heap.pop()           # 1 — O(log n)
```

`heapify` is **O(n)**, not O(n log n). The loop starts at the last internal
node, so most nodes are near the bottom and sift down only a level or two.

A heap is *partially* ordered. It promises the minimum on top and nothing more —
which is exactly why it is cheaper than sorting.

## Sorting

Three words first:

- **Stable** — equal keys keep their original relative order. Matters as soon
  as you sort records by a second field.
- **In place** — uses only a fixed amount of extra working memory.
- **Comparison-based** — decides order only by asking "is a before b?". Any
  such sort needs at least about n log n comparisons. That is a proven floor.

### The five families

| Family | Idea | Time | Use when |
|---|---|---|---|
| Quadratic | swap or insert neighbours | O(n²) | tiny or nearly-sorted input |
| Heap | build a heap, extract repeatedly | O(n log n) always | you cannot risk a bad case |
| Quick | partition around a pivot, recurse | O(n log n) average | the general default |
| Bin / counting | count occurrences, never compare | O(n + k) | integers over a small range |
| Radix | counting sort, one digit at a time | O(d(n+b)) | fixed-width integers or strings |

### Measured, at n = 4,000

| Sort | Time |
|---|---|
| bubble | 493.6 ms |
| selection | 213.3 ms |
| insertion | 189.1 ms |
| counting | 63.0 ms |
| heap | 5.6 ms |
| quick | 4.4 ms |
| radix | 1.4 ms |
| Timsort (built-in) | 0.5 ms |

Two things to notice. Bubble sort is a **thousand times** slower than the
built-in. And counting sort looks terrible here for an instructive reason: the
keys run to 999,999, so `k` dwarfs `n` and O(n + k) is really O(k). Give it
grades in 0..100 and it wins outright — the pre-condition doing its job.

### Choosing one

Default to `sorted()`. Depart from it only when you can name the property —
bounded keys, near-sorted input, a hard memory ceiling — that makes a
specialised sort win.

## Dynamic programming

Two conditions must both hold:

1. **optimal substructure** — the best answer is built from best answers to
   smaller versions;
2. **overlapping sub-problems** — the same smaller version is needed repeatedly.

Then: solve each sub-problem once and store the answer.

### Fibonacci

```python
from dsa708.algorithms import fib_naive, fib_rolling, count_naive_calls

count_naive_calls(30)      # 2,692,537 calls to answer 31 distinct questions
fib_rolling(30)            # same answer, 30 additions
```

Four forms, from O(2ⁿ) time to O(n) time and O(1) space — with no change to the
logic, only to what gets remembered.

### Binomial coefficients

`C(n, k) = C(n-1, k-1) + C(n-1, k)` — Pascal's triangle *is* the DP table. Two
loops replace an exponential recursion, and because the table only ever adds
whole numbers there is no rounding error and no giant factorial.

### Optimal binary search trees

Given how often each key is searched for, build the BST with the lowest average
search cost. **A balanced tree is often not the answer**: a frequently searched
key belongs near the root.

```python
from dsa708.algorithms import optimal_bst

cost, roots = optimal_bst(["A", "B", "C", "D"], [0.1, 0.2, 0.4, 0.3])
cost        # 1.7 — root is C, the most-searched key
```

### Longest common subsequence

On a match, take the diagonal plus one; otherwise the larger of above and left.
Then walk backwards from the corner to recover the string. This is how
`git diff` works: the LCS is the unchanged part, everything else is an edit.

### Optimal triangulation

Cut a convex polygon into triangles with non-crossing chords, minimising total
weight. The edge from corner `i` to corner `j` belongs to exactly one triangle;
its third corner `k` splits the shape in two.

**Same recurrence as optimal BST and matrix-chain multiplication.** Learn the
shape, not the instance.

## Checkpoint questions

1. A stack and a queue differ in exactly one way. What is it?
2. A heap is not fully sorted. What does it actually guarantee?
3. How do bin and radix sort beat the n log n floor?
4. Which property must the inner pass of radix sort have, and why?
5. What must be true about a problem before dynamic programming helps?
