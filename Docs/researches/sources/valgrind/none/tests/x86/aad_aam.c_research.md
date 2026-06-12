# Research: sources/valgrind/none/tests/x86/aad_aam.c

## Purpose
Exhaustively tests obscure 32-bit x86 `aam` and `aad` instructions and their condition flags over 16-bit input space.

## Important APIs/Data Structures
`parity`, inline assembly for `aam`/`aad`, `pushf`/`pop`, and flag bit extraction for CF/PF/AF/ZF/SF/OF are central.

## Control Flow
`main` loops over inputs for `aam`, checks quotient/remainder and selected flags, then loops over inputs for `aad`, checks packed result and flags, and prints begin/completed markers.

## Dependencies
Depends on 32-bit x86 support for `aam` and `aad` instructions.

## Integration Points
Integrates with Valgrind x86 instruction semantics and flag calculation coverage.

## Risks
The loops are large but deterministic. Some flags are read but not asserted because the architectural definitions are less useful for the test.

## Test/Build Signals
Expected stdout begins `test begins`, has no error lines, and ends `test completed`.
