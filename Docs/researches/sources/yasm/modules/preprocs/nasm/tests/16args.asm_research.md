# Research: sources/yasm/modules/preprocs/nasm/tests/16args.asm

## Purpose
Tests NASM multi-line macro invocation with sixteen arguments supplied through a single-line macro expansion.

## Important APIs/Data Structures
Uses `%define BLA16` for a comma-separated argument list and `%macro SUPERBLA16 16` with `%1` through `%16` parameter references.

## Control Flow
The assembler expands `BLA16`, invokes `SUPERBLA16`, substitutes each positional parameter into a `mov eax, ...` instruction, and emits code under `SECTION .text`.

## Dependencies
Depends on NASM preprocessor parameter counting, single-line macro expansion before multi-line macro binding, and ordinary x86 instruction encoding.

## Integration Points
Listed in the NASM preprocessor test distribution and run by `nasmpp_test.sh` through the generic `out_test.sh` harness.

## Risks
Regressions around two-digit macro parameters (`%10` through `%16`) can silently produce wrong substitutions. Argument splitting must preserve all sixteen values from the `%define`.

## Test/Build Signals
The paired `16args.hex` expected output validates successful expansion and binary encoding.
