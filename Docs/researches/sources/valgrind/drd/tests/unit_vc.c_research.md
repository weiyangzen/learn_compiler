# Research: sources/valgrind/drd/tests/unit_vc.c

## Purpose
This file is a standalone unit test for DRD's vector-clock implementation. It validates vector-clock initialization, combination, comparison, pretty-printing, reserve growth, and cleanup behavior.

## Important APIs/data structures
The test includes `drd/drd_vc.c` directly and defines Valgrind core replacement functions for allocation, reallocation, memory, formatting, output, assertion failure, and suppression checks. The central data structures are `VectorClock` and arrays of `VCElem` pairs such as `{ thread_id, clock_value }`.

## Control flow
`main()` calls `vc_unittest()`. That function initializes five vector clocks with different element sets, combines `vc1` and `vc2` into `vc3`, prints each clock, evaluates `DRD_(vc_lte)` relationships, repeatedly reserves vector-clock capacity in increasing and decreasing order, and cleans up allocated state.

## Dependencies
The test depends on DRD vector-clock internals and libc allocation, formatting, strings, and assertions. It uses `VG_()` replacement functions so the included DRD implementation can be linked outside the normal Valgrind core.

## Integration points
Like `unit_bitmap.c`, this is a direct internal unit test. It exercises `drd_vc.c` without launching DRD as a Valgrind tool and is suitable for catching implementation regressions in vector-clock operations.

## Risks
Direct inclusion of `drd_vc.c` couples this test to internal implementation details. The test prints diagnostic values but uses few explicit assertions around expected ordering results, so some semantic regressions could require output comparison by the surrounding test harness to be caught.

## Test/build signals
Successful execution exits zero after printing vector-clock strings and `vc_lte` results to stderr. Build failures usually indicate missing Valgrind type definitions or newly required `VG_()` hooks not stubbed in this file.
