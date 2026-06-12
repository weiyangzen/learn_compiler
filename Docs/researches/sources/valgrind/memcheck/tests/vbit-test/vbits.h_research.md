# Research: sources/valgrind/memcheck/tests/vbit-test/vbits.h

## Purpose
This header defines the V-bit and value containers used by vbit-test and declares the oracle functions implemented in `vbits.c`.

## Important APIs/Data Structures
`uint128_t` and `uint256_t` are arrays of 64-bit words. `vbits_t` records `num_bits` plus bit storage for 1, 8, 16, 32, 64, 128, or 256-bit V-bit masks. `value_t` mirrors the storage shape for concrete operand/result values. The declarations cover printing, constructors, equality, truncation/extension, logical operations, shifts, comparisons, vector lane transforms, narrowing, and add/sub propagation.

## Control Flow
As a header, it has no runtime control flow. It establishes the storage conventions that all test files follow, including the notable choice that `Ity_I1` values are stored in the 32-bit union variant.

## Dependencies
It includes `<stdint.h>`, `<stdio.h>`, and `<stdbool.h>`. Implementations depend on VEX type metadata through `vtest.h`, but this header intentionally keeps the V-bit type definitions independent.

## Integration Points
`vtest.h` includes this header so all harness components can embed `vbits_t` in operands and test data. `vbits.c`, arity-specific testers, diagnostics, and the Valgrind bridge all rely on these declarations.

## Risks
Any change to union layout or `Ity_I1` conventions must be coordinated with IR injection and Memcheck client requests. Function declarations expose several vector-specific contracts whose valid bit widths are narrower than the signatures alone imply.

## Test/Build Signals
Compilation of the vbit-test harness validates that all declared oracle functions are defined and that shared structures remain visible to every harness component.
