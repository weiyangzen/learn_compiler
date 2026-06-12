# Research: sources/valgrind/none/tests/riscv64/atomic.c

## Purpose
This RV64A test covers RISC-V atomic load-reserve/store-conditional and atomic memory operation instructions for 32-bit shared operations and 64-bit additions.

## Important APIs/data structures
The file includes `testinst.h` and is driven by macros such as `TESTINST_2_1_LRSC` and `TESTINST_1_2_AMOX`. Test functions are `test_atomic_shared()` and `test_atomic_additions()`.

## Control flow
`main()` calls both test functions. The shared section tests `lr.w`, `sc.w`, and `.w` AMOs including swap, add, xor, and/or, signed min/max, and unsigned min/max. The additions section repeats the same categories for `.d` instructions.

## Dependencies
It depends on RV64 assembler support for the A extension and on the shared `testinst.h` macro harness for register setup, inline assembly execution, and result printing.

## Integration points
The file connects directly to Valgrind's RV64 instruction decoder and executor for atomic instructions. The macros provide consistent output consumed by expected-output tests.

## Risks
Atomic instructions have memory-order and reservation semantics that are hard to emulate; this source focuses on single-threaded functional behavior. Incorrect sign extension for `.w` results is a key risk.

## Test/build signals
Successful execution prints section headers and per-instruction macro output matching `atomic.stdout.exp`. Build failure signals missing RV64A assembler support; output mismatch signals decode/execution drift.
