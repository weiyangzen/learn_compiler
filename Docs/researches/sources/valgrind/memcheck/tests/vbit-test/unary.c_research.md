# Research: sources/valgrind/memcheck/tests/vbit-test/unary.c

## Purpose
This file validates undefinedness propagation for unary VEX primitive operations.

## Important APIs/Data Structures
`test_unary_op` is the exported entry point. The local `check_result_for_unary` maps `undef_t` categories to expected `vbits_t` results using helpers for truncation, extension, upper-half extraction, lane-wide undefinedness, and 64x2 transpose behavior.

## Control Flow
The driver asserts that the operation has no immediate operand, computes the input bit width, then iterates every bit position. Each iteration sets exactly one input V-bit undefined, executes the operation under Valgrind IR injection, and compares the result.

## Dependencies
It depends on `vtest.h` and the V-bit helper APIs declared by `vbits.h`, including `onehot_vbits`, `undefined_vbits`, `truncate_vbits`, `left_vbits`, `upper_vbits`, `sextend_vbits`, `zextend_vbits`, and vector lane helpers.

## Integration Points
`main.c` calls this for one-operand operations after building `test_data_t`. `valgrind.c` performs the actual Memcheck V-bit set/read operations.

## Risks
Only propagation categories currently observed for unary ops are implemented. New unary `undef_t` assignments in `irops.c` require updates here or the harness will abort.

## Test/Build Signals
A successful unary operation contributes one test per input bit. Any actual/expected mismatch emits a structured complaint with operand value, result V-bits, and expected V-bits.
