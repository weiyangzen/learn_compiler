# Research: sources/valgrind/none/tests/ppc32/power6_bcmp.c

## Purpose

`power6_bcmp.c` tests the Power6 `cmpb` instruction. `cmpb` compares corresponding bytes of two words and returns `0xff` in each byte lane that matches, otherwise `0x00`.

## Important APIs and Data Structures

- `CMPB(result,a,b)` is a macro wrapping `cmpb` inline assembly.
- `mask` represents the expected byte-lane match result for one nonempty subset of the four byte lanes.
- `a` is constructed so bytes selected by `mask` equal `b`, while unselected bytes differ.
- `b` is a repeated-byte word built from `j * 0x1010101`.

## Control Flow

`main` iterates all nonzero four-lane masks from `1` to `15`. For each mask, it tries every pair of distinct byte values `j` and `k`. It constructs `a` from `j` in matching lanes and `k` in nonmatching lanes, constructs `b` as all `j`, executes `cmpb`, and verifies that the result equals `mask`. On mismatch it prints mask, operands, result, and exits with status `1`; otherwise the program exits `0`.

## Dependencies

- `<stdio.h>`, `<stdlib.h>`, and `<strings.h>`.
- GCC inline assembly.
- PPC assembler and CPU/emulator support for `cmpb`.
- Assumes a 32-bit byte-lane mask pattern even though locals are `long`; printed diagnostics cast to `unsigned long long`.

## Integration Points

This is a standalone Valgrind PPC instruction semantic test for byte-compare behavior. Unlike print-heavy tests, success is mostly indicated by silent exit status `0`; output appears only on failure.

## Risks

- `cmpb` availability depends on Power6-capable assembler/target support.
- The exhaustive nested loops are small enough for a test but still perform nearly one million comparisons.
- The test only covers 32-bit lane patterns; on a 64-bit target, `long` width may be larger than the tested mask construction.
- Failure diagnostics use hexadecimal without fixed width, so output shape may vary by platform.

## Test and Build Signals

The strongest success signal is process exit status `0` with no output. A failure prints four hexadecimal values: expected mask, operand `a`, operand `b`, and actual `cmpb` result, then exits with status `1`.
