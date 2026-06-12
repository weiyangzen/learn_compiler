# Research: sources/valgrind/memcheck/tests/vbit-test/util.c

## Purpose
This file provides diagnostics and thin utility wrappers for the vbit-test harness.

## Important APIs/Data Structures
Public functions include `panic`, `complain`, `print_opnd`, `is_floating_point_op_with_rounding_mode`, `get_num_operands`, `sizeof_irtype`, and `typeof_primop`. Static helpers classify floating-point `IRType`s and print `value_t` values for 1, 8, 16, 32, 64, 128, and 256-bit operands.

## Control Flow
`complain` prints the failing operation, all input operands, actual result, and expected V-bits. `is_floating_point_op_with_rounding_mode` asks VEX for operand/result types and detects the leading `Ity_I32` rounding-mode convention. `get_num_operands` counts non-invalid operands and subtracts the rounding-mode operand when present.

## Dependencies
It depends on `vtest.h`, VEX type APIs exposed through wrappers, and `memcheck.h` for `VALGRIND_MAKE_MEM_DEFINED` when printing possibly undefined values.

## Integration Points
All arity-specific tests use `complain` and `panic`. `main.c` uses rounding-mode and operand-count helpers when constructing `test_data_t`; `valgrind.c` also uses operand counts during execution.

## Risks
Printing logic must track `value_t` layout and host endianness. Misclassifying floating-point rounding-mode operands would shift operand types and corrupt test dispatch.

## Test/Build Signals
Build success requires VEX `typeOfPrimop` and `sizeofIRType` availability. Runtime failures are intentionally noisy and include enough operand/value context to compare Memcheck output against expected propagation.
