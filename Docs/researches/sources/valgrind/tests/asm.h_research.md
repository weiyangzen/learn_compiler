# Research: sources/valgrind/tests/asm.h

## Purpose
This header hides symbol-name spelling differences between Darwin assembly and other platforms for test assembly code.

## Important APIs/Data Structures
Defines `VG_SYM(x)` for inline assembly string operands and `VG_SYM_ASM(x)` for assembler files. On Darwin both add the leading underscore convention; elsewhere they preserve the symbol name.

## Control Flow
The preprocessor selects definitions based on `VGO_darwin` before assembly or C compilation.

## Dependencies
Depends only on Valgrind's configured `VGO_darwin` macro.

## Integration Points
Included by tests that need to refer to C symbols from inline assembly or assembly source while staying portable across Darwin and non-Darwin targets.

## Risks
Macros are token/string manipulation only; misuse outside assembly symbol contexts can produce surprising names. New platforms with different symbol decoration would require extending this header.

## Test/Build Signals
Compilation of assembly-heavy tests on Darwin and non-Darwin platforms validates the macros.
