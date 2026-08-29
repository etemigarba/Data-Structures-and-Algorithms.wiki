# Complexity Reference

The condensed version. The full table, including every method of every class,
is in [`docs/complexity-reference.md`](https://github.com/etemigarba/dsa708-python/blob/main/docs/complexity-reference.md).

## Notation

| Symbol | Meaning | Use it when |
|---|---|---|
| O(f) | upper bound, "no worse than" | quoting a cost — the default |
| Ω(f) | lower bound, "at least" | arguing something cannot be improved |
| Θ(f) | tight bound | upper and lower agree |

Three rules: count the steps, keep the fastest-growing term, drop constants.

## Growth at a glance

| Class | Doubling n | Everyday example |
|---|---|---|
| O(1) | no change | reading `array[7]`, a dict lookup |
| O(log n) | one more step | binary search, a balanced tree |
| O(n) | twice the work | scanning a list once |
| O(n log n) | a bit over twice | good sorting |
| O(n²) | four times | comparing every pair |
| O(2ⁿ) | squares | trying every subset |

## Python built-ins

| Structure | Index/key | Search | Insert end | Insert front |
|---|---|---|---|---|
| `list` | O(1) | O(n) | O(1)* | O(n) |
| `dict` | O(1) | O(1) | O(1) | n/a |
| `set` | n/a | O(1) | O(1) | n/a |
| `deque` | O(n) | O(n) | O(1) | O(1) |

\* amortised

The single most common Python performance bug: `x in some_list` is O(n);
`x in some_set` is O(1).

## Trees

| Structure | Search | Insert | Delete | Height |
|---|---|---|---|---|
| BST | O(h) | O(h) | O(h) | 1.39 log₂ n random, **n sorted** |
| AVL | O(log n) | O(log n) | O(log n) | ≤ 1.44 log₂ n |
| Red-black | O(log n) | O(log n) | — | ≤ 2 log₂(n+1) |
| Trie | O(len key) | O(len key) | O(len key) | max key length |

All traversals are O(n) time. In/pre/post-order need O(h) space; level-order
needs O(n).

## Heaps and queues

| Operation | Time |
|---|---|
| Queue enqueue / dequeue | O(1) |
| Heap peek | O(1) |
| Heap push / pop | O(log n) |
| `heapify` | **O(n)** |
| `n_smallest(data, k)` | O(n log k) |

## Sorting

| Algorithm | Best | Average | Worst | Space | Stable |
|---|---|---|---|---|---|
| bubble | O(n) | O(n²) | O(n²) | O(1) | yes |
| insertion | O(n) | O(n²) | O(n²) | O(1) | yes |
| selection | O(n²) | O(n²) | O(n²) | O(1) | no |
| heap | O(n log n) | O(n log n) | O(n log n) | O(1) | no |
| quick | O(n log n) | O(n log n) | O(n²) | O(log n) | no |
| counting | O(n+k) | O(n+k) | O(n+k) | O(n+k) | yes |
| radix | O(d(n+b)) | O(d(n+b)) | O(d(n+b)) | O(n+b) | yes |
| Timsort | O(n) | O(n log n) | O(n log n) | O(n) | yes |

Comparison sorts cannot beat n log n — a proven bound. Counting and radix
escape it by not comparing, which is why their pre-conditions are stronger.

## Dynamic programming

| Problem | Time | Space |
|---|---|---|
| `fib_naive` | O(2ⁿ) | O(n) |
| `fib_rolling` | O(n) | **O(1)** |
| `binomial` | O(nk) | O(nk) |
| `binomial_row` | O(nk) | **O(k)** |
| `optimal_bst` | O(n³) | O(n²) |
| `lcs_length` | O(mn) | **O(min(m,n))** |
| `lcs` | O(mn) | O(mn) |
| `optimal_triangulation` | O(n³) | O(n²) |

## Checking a claim yourself

```python
from dsa708.analysis.complexity import growth_ratios, classify

ratios = growth_ratios(lambda n: list(range(n)), my_function, [1000, 2000, 4000])
[classify(r) for r in ratios]
```

Use sizes large enough that each run takes a few milliseconds, or you are
measuring noise rather than growth.
