# Research: sources/valgrind/drd/tests/unit_bitmap.c

## Purpose
This file is a standalone unit test for DRD's bitmap implementation. It validates address-range access marking, load/store bit clearing, equality, merge behavior, and boundary handling across bitmap address granularity and large address values.

## Important APIs/data structures
The test includes implementation files directly: `coregrind/m_xarray.c`, `coregrind/m_poolalloc.c`, `coregrind/m_oset.c`, and `drd/drd_bitmap.c`, plus `drd/pub_drd_bitmap.h`. It provides replacements for required `VG_()` and `DRD_()` core hooks, including allocation, memory routines, message output, assertion failure, and suppressed-address stubs.

The key test data is `s_test1_args`, a table of addresses, sizes, and `BmAccessTypeT` values. `bm_equal_print_diffs()` compares two `struct bitmap` instances and prints differing read/write bits when verbose mode is enabled.

## Control flow
`main()` parses `-s`, `-t`, and `-q` for outer loop step, inner loop step, and quiet output. It initializes the bitmap module, runs `bm_test1()`, `bm_test2()`, and `bm_test3()`, then cleans up.

`bm_test1()` marks a representative set of load/store ranges, verifies per-address presence via `DRD_(bm_has_1)`, then checks idempotent merging. `bm_test2()` verifies `DRD_(bm_equal)` distinguishes different high-address regions and access types. `bm_test3()` is a torture test that repeatedly sets and clears load, store, and combined ranges across addresses around bitmap word and higher-address boundaries.

## Dependencies
The test depends on DRD bitmap internals and selected Valgrind core container/allocation implementations. It uses libc for assertions, I/O, allocation, strings, and `getopt`. Some high-address cases are platform-gated for 64-bit Valgrind platforms.

## Integration points
This is a low-level DRD implementation test rather than a client program under the tool. By including DRD implementation files and replacing Valgrind core functions, it can run as a conventional test executable while exercising internal bitmap routines.

## Risks
Directly including implementation `.c` files makes the test sensitive to internal symbol and helper changes. Several replacement `VG_()` functions abort if unexpectedly used, so new bitmap dependencies can turn into assertion failures. The nested range loops can become expensive if step sizes are too small or bounds are widened.

## Test/build signals
Expected runtime output includes start/end markers on stderr. Failure signals are assertion aborts or printed bitmap differences. Quiet mode suppresses verbose deletion/diff output, but assertions still validate the bitmap state.
