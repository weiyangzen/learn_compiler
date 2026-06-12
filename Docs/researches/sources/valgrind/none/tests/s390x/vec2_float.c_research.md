# Research: sources/valgrind/none/tests/s390x/vec2_float.c

## Purpose
Focuses on vector floating-point instructions using fixed vectors, including unary, binary, ternary, scalar compare, and floating test-data-class/immediate cases. It prints vector and CC results in a deterministic format.

## Important APIs/Data Structures
Defines a byte-vector carrier `charvec`, conversion macros, lane-typed structs for integer and floating views, constants including infinities and NaNs, and dump helpers for each result format. Macro families generate instruction runners from raw opcode fields.

## Control Flow
`main()` calls grouped runners: unary ops, binary ops, ternary ops, scalar compares, and VFTCI-style tests. Each generated test executes inline `.insn` and prints decoded result lanes and CC when relevant.

## Dependencies
Uses `<stdio.h>`, GCC vector extensions, floating constants, and raw s390x vector opcode encodings. It is self-contained and does not include `vector.h`.

## Integration Points
Adds fixed-input floating vector coverage for Valgrind, especially edge values such as NaNs, infinities, signed zero, scalar lanes, and condition-code extraction.

## Risks
NaN formatting and payload behavior can vary if emulation does not preserve architectural details. Raw opcode/immediate fields are maintenance-sensitive, and some macros use type-punning through vector byte carriers.

## Test/Build Signals
Passing output is deterministic for a given floating-point model. Diffs usually localize to a named instruction group and result dump format.
