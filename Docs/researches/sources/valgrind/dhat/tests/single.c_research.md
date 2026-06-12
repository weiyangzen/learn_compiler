# Research: sources/valgrind/dhat/tests/single.c

## Purpose

`single.c` is a minimal one-allocation DHAT regression. It verifies the viewer and DHAT output path for the common case where the root display node is also the only program point.

## Important APIs/data structures

The program uses `malloc(16)` and three writes to `a[0]`. It intentionally does not free the allocation before returning.

## Control flow

`main()` allocates 16 bytes as an `int*`, writes the first four bytes three times through three assignments, and exits. The allocation remains live at process end, so DHAT should report bytes/blocks at t-end equal to total and t-gmax for that program point.

## Dependencies

The test depends on DHAT heap-mode allocation replacement, write instrumentation, process-end retirement of live blocks, and access histogram capture for small allocations.

## Integration points

`single` is listed in `Makefile.am` with expected regression files. `dh_test.js` includes a `single` fixture with exact viewer output showing one 16-byte block, 12 bytes written, no reads, and an access histogram where the first four bytes have count 3.

## Risks

Compiler optimization might collapse repeated writes if it proves the allocated memory is unused, although running under the test harness generally preserves the memory operations as translated code. If the allocation is optimized away, the fixture would fail.

## Test/build signals

Expected signals are one allocation program point, 16 total/live bytes, one live block at t-end, 12 write bytes, zero read bytes, and a small access histogram in viewer output.
