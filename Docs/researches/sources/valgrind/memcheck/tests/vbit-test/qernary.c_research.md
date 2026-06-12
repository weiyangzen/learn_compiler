# Research: sources/valgrind/memcheck/tests/vbit-test/qernary.c

## Purpose
This file tests four-operand VEX primitive operations by injecting one undefined input bit at a time and checking how it propagates to the result.

## Important APIs/Data Structures
The exported API is `test_qernary_op(const irop_t *, test_data_t *)`. It uses `opnd_t` entries inside `test_data_t`, `vbits_t` expected values, and `undef_t` categories from each `irop_t`.

## Control Flow
For each of four operands, all operands are reset to fully defined V-bits. The current operand receives a one-hot undefined bit for each bit position, `valgrind_execute_test` runs the injected operation, and `check_result_for_qernary` compares the observed result against the oracle.

## Dependencies
It depends on `vtest.h` for type declarations and helper prototypes such as `defined_vbits`, `onehot_vbits`, `undefined_vbits`, `or_vbits`, `equal_vbits`, `complain`, and `panic`.

## Integration Points
`main.c` dispatches here when `IRICB_vbit_payload.num_operands` is four. The file relies on `valgrind.c` to set input V-bits and read result V-bits after IR injection.

## Risks
Immediate operands are asserted unsupported here. Only `UNDEF_ALL` and `UNDEF_SAME` are modeled, so any four-operand op assigned another propagation kind will abort through `panic`.

## Test/Build Signals
The return value is the number of one-hot tests executed. A clean run is silent unless verbose mode is enabled; mismatches print the operator, operands, actual result, and expected V-bits.
