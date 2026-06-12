# Research: sources/yasm/modules/dbgfmts/dwarf2/tests/pass32/dwarf32-err.asm

## Purpose
`dwarf32-err.asm` is a negative-test input for DWARF2 `.loc` directive parsing in 32-bit GAS mode.

## Important APIs/data structures
The file consists of deliberately malformed or boundary-case `.loc` directives. It covers missing arguments, wrong types, negative file numbers, nonconstant expressions, missing qualifier values, invalid `is_stmt`, negative `isa`, and unrecognized qualifiers. Some assignment-style variants are commented out.

## Control flow
There is no executable control flow. The assembler processes each directive in order and should emit errors or warnings matching the companion `.errwarn` fixture.

## Dependencies
The test depends on the GAS parser and DWARF2 debug format being active. It depends on `yasm_dwarf2__dir_loc()` validation paths and warning/error propagation.

## Integration points
This input directly exercises directive parsing in `dwarf2-line.c`, especially valparam handling for both GAS-style `is_stmt 1` and NASM-style-like keyed parsing cases.

## Risks
Diagnostic wording and ordering are part of the expected output, so harmless refactors to messages can break the fixture. The file intentionally lacks surrounding sections for some cases, which means syntax validation order matters.

## Test/build signals
The pass32 script should assemble this file expecting diagnostics, not a clean object. Matching `dwarf32-err.errwarn` is the success signal.
