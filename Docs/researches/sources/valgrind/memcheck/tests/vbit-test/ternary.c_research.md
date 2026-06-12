# Research: sources/valgrind/memcheck/tests/vbit-test/ternary.c

## Purpose
This file implements V-bit propagation checks for three-operand VEX primitive operations.

## Important APIs/Data Structures
`test_ternary_op` is the exported test driver. `check_result_for_ternary` computes expected `vbits_t` values from the operation descriptor's `undef_kind` and the three input operands in `test_data_t`.

## Control Flow
The driver iterates over operands 0 through 2. For each operand, it defines all operands, then walks each bit position in the selected operand with a one-hot undefined V-bit. It executes the operation through `valgrind_execute_test` and validates the result.

## Dependencies
It includes `vtest.h`, using the shared operand structures, bit-width helpers, Valgrind execution bridge, V-bit constructors, logical combination helpers, and diagnostic functions.

## Integration Points
`main.c` routes three-operand operations here after VEX injection initialization. The expected-value logic relies on `irops.c` assigning only supported `undef_t` classes to ternary operations.

## Risks
The `UNDEF_SOME` case is deliberately weak: it accepts any nonzero result V-bit pattern and only fails when undefined inputs produce a completely defined result. That makes it useful for coarse coverage but not exact propagation validation.

## Test/Build Signals
The test count equals the total bit width across all three operands. Failures are surfaced through `complain`; unsupported propagation classes trigger `panic(__func__)`.
