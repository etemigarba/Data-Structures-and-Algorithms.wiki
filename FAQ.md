# FAQ

## Using the code

### Do I need permission to use this in my own course?

No. The MIT licence plus the notice in `LICENSE` make it explicit: adopt, edit,
refactor, translate, fork and teach from it without contacting anyone.
Attribution is appreciated but is not a condition of use beyond the MIT terms.

### Why Python 3.12?

`zip(..., strict=True)`, modern `Protocol` generics and the typing syntax used
throughout. Nothing in the *ideas* needs 3.12 — the concepts transfer to Java,
C++ or Go unchanged — but the code as written will not import on 3.11.

### Why are there no dependencies?

Because there is no honest reason for one. Everything here is standard library:
`array`, `bisect`, `collections`, `heapq`, `functools`, `itertools`, `math`,
`random`, `time`, `tracemalloc`. A teaching repository that needs a build
toolchain has failed before the first lecture.

### Why do the sorts return a new list instead of sorting in place?

A uniform contract makes the tests and benchmarks trivial, and a library that
silently rearranges its caller's data is a bug magnet. In-place algorithms copy
once and then work in place, so the O(1) *working space* claim still describes
the algorithm honestly. The slides mutate in place, which is clearer on a
slide; the difference is recorded in `docs/slide-to-code-map.md`.

### Should I use these structures in production?

Hand-roll a structure once to understand it, then use `list`, `dict`, `set`,
`collections.deque` and `heapq` forever after. The built-ins are C, they are
correct, and they have had decades of tuning. `heap_sort_via_heapq` beating the
hand-written `heap_sort` by 4.7× in the benchmarks makes the point better than
any argument.

## About the course material

### Three slide results are wrong. What happened?

Verifying the slide code against independent calculation turned up three
defects. The repository implements the correct values and the tests pin them:

| Slide | Printed | Correct | Why |
|---|---|---|---|
| 46 | `optimal_bst(...) # 1.9` | **1.7** | Exhaustive enumeration of all 14 trees over 4 keys confirms 1.7. The optimal tree roots at C: 0.1×3 + 0.2×2 + 0.4×1 + 0.3×2 = 1.7 |
| 48 | `optimal_triangulation(square) # 4.828` | **6.828** | The unit square splits into two triangles of perimeter 2+√2, so 4+2√2 = 6.828. The printed value is 2+2√2, which is not a triangulation weight |
| 44 | memoised `fib(30)` ≈ 41 calls | **31** | One execution per distinct sub-problem, F(0) to F(30) |

In each case the slide's *code* was right and the printed *result* was wrong.
Full analysis in `docs/slide-to-code-map.md`.

### Why is red-black deletion not implemented?

The slides cover insertion only, and deletion needs a second fixup with six
mirrored cases — a substantial amount of code that teaches little the insertion
fixup has not already taught. `AVLTree` supports balanced deletion, so nothing
in the course is blocked. The omission is stated in the module docstring rather
than left to be discovered.

### Why does counting sort look slow in the benchmarks?

Because the benchmark feeds it keys up to 999,999 with only 4,000 items, so
`k` dwarfs `n` and O(n + k) collapses to O(k). It allocates a million counters
to sort four thousand values. Feed it exam grades in 0..100 and it beats
everything. This is the documented pre-condition earning its place, and it is
deliberately left in the benchmark as a teaching moment.

## Studying

### Which deck should I read first?

The lecture-notes deck explains the ideas; the practical deck shows the code;
this repository runs it. Read the notes before the lab, the practical slides
during it, and use the repository to check anything you doubt.

### How do I know if I have understood something?

Two tests. Can you explain the structure to someone without writing code? And
can you say what would break if you had chosen the obvious alternative? The
capstone marks the second one explicitly.

### The docstrings mention pre-conditions I cannot see enforced. Why?

Some pre-conditions cost more to check than the operation they guard. Verifying
that an array is sorted is O(n); the binary search it protects is O(log n).
Checking would make the function slower than the linear scan it replaces. So it
is documented and owned by the caller — which is what a contract is for.

### Are the benchmark numbers reproducible?

The timings are not — they depend on hardware, Python build and system load.
Four results are, because they are properties of the algorithms:

| Result | Value |
|---|---|
| Resizes for 100,000 appends | 17 |
| Comparisons to binary-search 1,000,000 items | 20 |
| AVL height after 10,000 sorted inserts | 13 |
| Naive `fib(30)` calls | 2,692,537 |

If those differ on your machine, something is genuinely wrong.

## Contributing

### I found a bug. What now?

Open an issue or a pull request — see **[[Contributing]]**. Neither is expected;
forking and fixing it in your own copy is a perfectly good outcome.

### Can I add my own structure?

Yes. If you want it merged, follow the existing conventions: a docstring with
pre-conditions, post-conditions and complexity; tests covering the edge cases
(empty, one element, duplicates, sorted, reverse-sorted); and an entry in
`docs/slide-to-code-map.md` if it corresponds to slide content.
