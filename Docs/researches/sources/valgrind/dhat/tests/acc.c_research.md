# Research: sources/valgrind/dhat/tests/acc.c

## Purpose

`acc.c` is a DHAT heap-mode regression program focused on per-byte access histograms. It creates allocations with predictable write/read distributions, histogram line wrapping, threshold behavior, and counter saturation behavior.

## Important APIs/data structures

The file uses plain C allocation and memory APIs: `malloc`, `calloc`, and `free`. Helper wrappers `m1()` and `m2()` create distinct allocation program points for the high-access saturation tests.

## Control flow

`main()` performs several independent allocation/free sequences. A 32-byte `char` allocation writes byte `i` exactly `i` times. A 20-byte `int` allocation creates sparse and repeated accesses. A 33-byte `calloc` forces viewer access display onto a second line. A 1024-byte allocation remains within DHAT's automatic histogram threshold and receives many reads/writes. A 1025-byte allocation exceeds the automatic threshold and should not show exact accesses. Two pairs of 100-byte `int` allocations then exercise high-but-finite access counts and counts above the 0xffff latch value that the viewer treats as infinity.

## Dependencies

The test depends on DHAT heap mode's instrumentation of loads/stores and histogram limit constants in `dh_main.c`. It includes standard headers only.

## Integration points

The program is listed in `tests/Makefile.am` and is paired with `acc.vgtest` and `acc.stderr.exp`. Some fixture content in `dh_test.js` mirrors this program's output to validate viewer access rendering.

## Risks

Compiler optimization can alter memory access counts if loops are optimized too aggressively, though the Valgrind test build flags and observable memory stores usually keep the intended behavior. Exact counts also depend on DHAT's treatment of implicit allocator or libc accesses, so expected outputs should focus on stable program points.

## Test/build signals

Successful regression output should show access histograms for allocations up to 1024 bytes, no exact histogram for 1025 bytes, wrapping across 32 entries per viewer line, and infinity-style rendering for saturated counts in the browser fixture.
