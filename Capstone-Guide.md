# Capstone Guide

Build a route-planning engine over a city map, then justify every structure you
chose with measurements.

**Weight:** 40% of the course.

## What is provided

`src/dsa708/capstone/` contains a complete reference implementation:

| Module | Contains |
|---|---|
| `graph.py` | `RouteGraph` — adjacency list on `DynamicArray`, name index on `ChainedHashTable`, autocomplete on `Trie` |
| `router.py` | `shortest_route`, `all_distances` — Dijkstra on `OwnPriorityQueue` |
| `itinerary.py` | `cheapest_tour` — bitmask DP over subsets |
| `data.py` | A 13-town sample map of south-eastern Nigeria |
| `cli.py` | `python -m dsa708 {route,tour,suggest,reach,map}` |

```bash
python -m dsa708 route "Port Harcourt" Enugu
# Port Harcourt -> Aba -> Umuahia -> Enugu  (180)

python -m dsa708 tour "Port Harcourt" Aba Owerri Awka
python -m dsa708 suggest Ab
```

Read it, then replace it. Submitting the reference implementation unchanged
earns nothing; the marks are in the analysis.

## The three tracks

### 1. Structures

- An adjacency list on your own dynamic array
- A hash index mapping place names to node ids
- A trie for place-name autocomplete
- A binary heap for the search frontier

### 2. Algorithms

- Dijkstra's shortest path, using your priority queue
- Binary search over sorted edge weights
- A dynamic program for the cheapest multi-stop itinerary
- LCS to diff two routes

### 3. Evidence

- Complexity claimed in every docstring
- A timing table across n = 10³ … 10⁶
- A memory profile using `tracemalloc`
- Tests for the edges: empty graph, one node, disconnected components

## The deliverable

A repository that:

1. installs from a clean clone;
2. passes its own tests;
3. prints its own benchmark table;
4. contains a two-page report answering **one question**:

> For each structure you used, what would have broken if you had chosen the
> obvious alternative?

That question carries the report. "I used a heap" is worth nothing. "I used a
heap because a linear scan of the frontier turns Dijkstra from O((V+E) log V)
into O(V²), and here is the measurement at V = 10,000" is worth everything.

## Worked example of the argument

```python
from dsa708.queues import OwnPriorityQueue      # O(log n) push/pop

# The obvious alternative: scan a list for the minimum each time.
def pop_min(frontier):                          # O(n) per pop
    best = min(frontier, key=lambda pair: pair[1])
    frontier.remove(best)
    return best
```

Both are correct. On the 13-town sample map, the difference is unmeasurable. At
10,000 nodes it is the difference between a page loading and a page timing out.
Measure it and put the table in your report.

## Marking

| Criterion | Weight |
|---|---|
| Correct structures, working together | 40 |
| Measurement and plots | 30 |
| Analysis of the results | 20 |
| Tests, including edge cases | 10 |

## Common failures

| Failure | Why it costs marks |
|---|---|
| Using `dict` and `heapq` throughout | The point is to show your own structures working |
| Quoting complexity without measuring | "No benchmark, no claim" |
| Benchmarking at n = 100 | Every algorithm is fast at n = 100 |
| No edge-case tests | Empty graph and disconnected components are where code breaks |
| A report that describes what you built | The question is what would have broken otherwise |

## Extension ideas

- A* search with a geographic heuristic, compared against plain Dijkstra
- Time-dependent edge weights (rush hour), and what that does to correctness
- Contraction hierarchies for repeated queries on a fixed map
- Serialise the graph and measure load time against rebuild time
