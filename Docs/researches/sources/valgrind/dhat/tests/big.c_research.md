# Research: sources/valgrind/dhat/tests/big.c

## Purpose

`big.c` builds a deliberately shaped allocation call tree for DHAT viewer testing. The function nesting and allocation sizes are chosen to exercise radix-tree construction, sorting by total bytes, insignificant-node aggregation, and differences between total, t-gmax, and t-end values.

## Important APIs/data structures

- Macro `F(f, parent)` defines one-line allocation wrapper functions.
- Wrapper chains such as `a -> b1 -> c1 -> d1` and `g -> h -> i -> ...` create predictable stack-frame sequences.
- `malloc` and `free` are the only runtime APIs used.

## Control flow

`main()` calls each leaf allocation function in the tree. Most allocations are leaked intentionally so they remain live at process end. The first large allocation through `d1(706)` is freed so final live values differ from total and global maximum values. Multiple small leaves under `v` and elsewhere are marked by comments as insignificant for total-byte sorting. A final direct `malloc(10)` from `main()` adds a program point without wrapper ancestry.

## Dependencies

The test depends on DHAT recording allocation stack traces with enough detail to distinguish wrapper functions and on the viewer's radix-tree logic preserving shared prefixes. It uses only standard `stdlib.h`.

## Integration points

`big` is built by `Makefile.am` with `-Wno-unused-result` because many `malloc` results are intentionally leaked/ignored. `dh_test.js` includes a large `big` fixture with expected outputs for total bytes, short-lived blocks, and t-gmax sorting.

## Risks

Inlining would collapse or alter the intended call tree, so compiler settings matter. C library or compiler treatment of `malloc` wrappers can affect stack frames. The function name `j1` is avoided because it can collide with a C builtin.

## Test/build signals

Viewer output should show the expected hierarchical tree, aggregated insignificant nodes, direct `main` allocation, and different t-end values because `d1p` is freed before program exit. Regression failure often indicates stack-frame, inlining, or viewer tree-construction changes.
