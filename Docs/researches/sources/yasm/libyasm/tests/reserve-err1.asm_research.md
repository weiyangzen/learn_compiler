# Research: sources/yasm/libyasm/tests/reserve-err1.asm

## Purpose
Negative test for invalid `res*` reserve directives in normal and BSS sections, including `rest`.

## Important APIs/Data Structures
Uses label `a`, `resb`, `resw`, `resd`, `resq`, and `rest` with negative, floating, oversized, and symbolic counts.

## Control Flow
The same invalid reserve patterns are issued before and inside `[section .bss]` so diagnostics can be compared across section types.

## Dependencies
Depends on NASM directive parsing, expression type checking, reserve bytecode generation, and error reporting.

## Integration Points
Integrates with assembler validation that reserve counts must be integer, non-negative, and representable for the directive.

## Risks
Risk is accepting invalid reserve sizes, producing overflowed uninitialized storage, or emitting inconsistent diagnostics outside BSS.

## Test/Build Signals
Expected test signal is assembler failure with the matching `.errwarn` diagnostics, not successful output.
