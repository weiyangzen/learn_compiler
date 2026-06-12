# Research: sources/valgrind/none/tests/riscv64/compressed.c

## Purpose
This RV64C test exercises compressed 16-bit RISC-V instructions across the three compressed instruction quadrants.

## Important APIs/data structures
The source relies on `testinst.h` macros including integer, load/store, floating load/store, jump-range, and branch-condition variants. Functions are `test_compressed_00`, `test_compressed_01`, and `test_compressed_10`.

## Control flow
`main()` calls the three quadrant functions. Quadrant 0 tests stack-relative adds and compressed loads/stores. Quadrant 1 tests nops, immediates, arithmetic, logical operations, word operations, jumps, and zero branches. Quadrant 2 tests shifts, stack loads/stores, jumps, moves, and adds.

## Dependencies
It depends on RV64 assembler support for the C extension and on floating-point support where compressed FP load/store instructions are assembled.

## Integration points
The test is a broad decoder/executor surface for Valgrind's RV64 compressed-instruction support. It also checks correct program-counter movement for compressed branch and jump encodings.

## Risks
Compressed immediate encodings are dense and easy to decode incorrectly. Branch target ranges, stack-pointer special cases, and sign extension are high-risk areas.

## Test/build signals
Expected output is the printed quadrant headers and deterministic macro output matching `compressed.stdout.exp`. Assembler rejection or output mismatch identifies C-extension coverage problems.
