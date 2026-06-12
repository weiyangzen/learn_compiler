# Research: sources/yasm/modules/preprocs/nasm/tests/orgsect.asm

## Purpose
Tests NASM preprocessing around `ORG`, labels, structures, and section-sensitive symbol output.

## Important APIs/Data Structures
Uses `ORG 100h`, a label, `db`, `STRUC Foo`, a local field `.bar resb 4`, `ENDSTRUC`, and `dw label`.

## Control Flow
The preprocessor must pass NASM-style structure directives and labels through with compatible macro expansion so the assembler emits the expected binary.

## Dependencies
Depends on built-in standard macros or directives that implement `STRUC`/`ENDSTRUC` behavior in NASM compatibility mode.

## Integration Points
Included in NASM preprocessor tests and compared with `orgsect.hex`.

## Risks
Structure macro definitions and local-label handling can affect generated symbols and offsets. `ORG` changes address calculations used by `dw label`.

## Test/Build Signals
Expected `.hex` output validates binary location behavior and structure preprocessing.
