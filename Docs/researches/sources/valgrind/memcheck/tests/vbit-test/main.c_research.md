# Research: sources/valgrind/memcheck/tests/vbit-test/main.c

## Purpose
This file is the executable entry point for the Memcheck V-bit primitive operation tester. It enumerates VEX `IROp`s, prepares operand/result metadata, initializes Valgrind IR injection, and dispatches each operation to the appropriate arity-specific test function.

## Important APIs/Data Structures
`new_test_data` allocates and initializes `test_data_t`, fills operand and result `IRType`s from `typeof_primop`, and accounts for floating-point rounding-mode operands. `fixup_irops` mutates selected Power descriptors to mark immediate operands. The global `verbose` controls trace detail.

## Control Flow
`main` parses `-v`/`--help`, refuses to run outside Valgrind, fixes special IROps, then loops from `Iop_INVALID + 1` to `Iop_LAST`. For each supported descriptor, it skips unknown propagation, builds `test_data_t`, creates an `IRICB`, initializes VEX injection, dispatches by operand count, and frees the test data.

## Dependencies
It depends on `valgrind.h` for `RUNNING_ON_VALGRIND`, `vtest.h` for shared types and function prototypes, and VEX type metadata through `typeof_primop`.

## Integration Points
This is the coordinator for `irops.c`, `valgrind.c`, `unary.c`, `ternary.c`, `qernary.c`, and the declared binary test path. Its `IRICB` setup is consumed by Valgrind client requests in `valgrind.c`.

## Risks
The harness assumes contiguous `IROp` enum values. Floating-point ops only test one rounding mode, so rounding-mode-specific propagation differences can be missed. Running natively always fails by design.

## Test/Build Signals
Expected runtime under Memcheck is successful completion, optionally with counts of unary, binary, ternary, and qernary tests. Any mismatch prints detailed complaints; unsupported or unknown propagation ops are explicitly skipped.
