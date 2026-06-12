# Research: sources/valgrind/none/tests/s390x/spechelper-tm.c

## Purpose
Validates condition-code and conditional-branch behavior for `tm` in Valgrind's s390x spechelper path. The cases distinguish zero masks, clear selected bits, fully set selected bits, and mixed selections for a byte memory operand.

## Important APIs/Data Structures
The `branch(mask, i2, _v1)` macro executes `tm` with an immediate mask, branches using `brc`, and returns branch-taken state. Scenario functions cover five cases: zero value, zero mask, selected bits clear, all selected bits set, and mixed selected bits, each trying all 16 branch masks.

## Control Flow
`main()` runs the scenario functions in sequence. For each condition-code class, the source counts correct versus incorrect branch outcomes and emits `OK` only when the encoded matrix matches actual behavior.

## Dependencies
Depends on `<stdio.h>` and s390x inline assembly. It uses immediate mask operands inside asm strings, `mvi` for recording branch state, and `cc` clobbers.

## Integration Points
Complements the non-spechelper `tm` test by verifying the optimized instruction-plus-branch path used by Valgrind for s390x condition-code consumers.

## Risks
The file is non-portable and relies on exact CC definitions for test-under-mask. The expected mask matrix is repetitive and hand-maintained, so maintenance errors can masquerade as execution bugs.

## Test/Build Signals
A passing run prints `OK` for every scenario. Any `FAILED` line signals incorrect CC generation, leftmost-selected-bit handling, or branch-mask mapping.
