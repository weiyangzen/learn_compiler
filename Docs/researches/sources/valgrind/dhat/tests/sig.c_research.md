# Research: sources/valgrind/dhat/tests/sig.c

## Purpose

`sig.c` tests DHAT viewer sorting and significance behavior when a tree contains both significant and insignificant nodes across multiple metric families. It creates allocations that are significant under high-access sorts and insignificant under zero-read/write sorts, and vice versa.

## Important APIs/data structures

- Macro `F(f, parent)` creates allocation wrapper functions under roots `am`, `bm`, `cm`, and `dm`.
- `access(char* p, size_t n)` performs many writes followed by reads to produce high access rates.
- `malloc` is the allocation source.

## Control flow

Wrapper functions create predictable stack frames. `main()` allocates through each wrapper path. Some allocated blocks are passed to `access()`, which writes each byte 1499 times and then reads each byte once. Other allocations are left unaccessed. Sizes are arranged so different nodes cross or miss significance thresholds for zero reads/writes, low access, and high write sorts.

## Dependencies

The test depends on DHAT heap-mode read/write instrumentation and viewer significance calculations in `gSelectData`, `sigTree()`, and `appendTreeInner()`. It includes only `stdlib.h`.

## Integration points

`sig` is built by `Makefile.am` and paired with `sig.vgtest`/`sig.stderr.exp`. `dh_test.js` includes `sig` and `sig2` fixtures with expected output for zero-read/write, low-access, high-write, and tiny-block metric views.

## Risks

Inlining or optimized-away memory accesses could alter stack shapes or access counts. The high-access loop is intentionally large; changing DHAT's access saturation/formatting can affect viewer expected text. Because allocations are leaked, process-end retirement behavior matters.

## Test/build signals

Passing viewer tests should show correct self-significant nodes, descendant-significant abbreviated ancestors, and aggregated insignificant siblings for several sort metrics. Heap regression output should show stable totals and access counts after filtering.
