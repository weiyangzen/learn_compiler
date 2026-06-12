# Research: sources/valgrind/memcheck/tests/vbit-test/vtest.h

## Purpose
This is the main shared header for the vbit-test harness. It defines operation metadata, operand/test containers, propagation categories, helper prototypes, and small inline utilities.

## Important APIs/Data Structures
`undef_t` enumerates expected undefinedness propagation models such as `UNDEF_ALL`, `UNDEF_SAME`, truncation/extension, shifts, logical ops, exact compares, vector lane classes, narrowing, and unknown propagation. `irop_t` describes one VEX operation, including opcode, name, propagation kind, immediate operand metadata, and architecture flags. `opnd_t` and `test_data_t` carry operand/result types, values, V-bits, and rounding mode.

## Control Flow
The header itself only provides inline `bitsof_irtype` and `host_is_big_endian`. Runtime behavior is supplied through the declared APIs for lookup, operand counting, arity-specific testing, Valgrind execution, diagnostics, and VEX wrappers.

## Dependencies
It includes `<stdint.h>`, `libvex.h`, and `vbits.h`. That ties the harness to VEX `IROp`/`IRType` definitions and to the local V-bit representation.

## Integration Points
Every vbit-test C file includes this header. It is the contract between `main.c`, `irops.c`, `valgrind.c`, `util.c`, and the arity-specific test drivers.

## Risks
The `undef_t` enum is a cross-file protocol: adding or reclassifying propagation kinds requires updating the table in `irops.c` and the relevant checker. `MAX_OPERANDS` is fixed at four, matching the harness dispatch.

## Test/Build Signals
Build success confirms that VEX and Memcheck headers provide the expected types and client-request structures. Runtime test counts and complaints indirectly validate that the shared metadata matches operation arity and bit width.
