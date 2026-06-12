# Research: sources/yasm/modules/objfmts/bin/tests/bintest.asm

## Purpose
This is a DOS `.COM`-style flat binary fixture that exercises text, data, BSS, local labels, and cross-section references.

## Important APIs/Data Structures
The file uses `[BITS 16]`, `[ORG 0x100]`, sections `.text`, `.data`, `.bss`, labels `endX`, `start`, `.loop`, `datasym`, `bssptr`, `dataptr`, `textptr`, and `bss_sym`, plus DOS interrupt `int 0x21`.

## Control Flow
At runtime the program jumps to `start`, writes a comma into BSS, copies data through pointers, prints the string twice through DOS service 9, then jumps through `textptr` to `endX`, which exits through DOS service `0x4c`.

## Dependencies
It depends on 16-bit x86 encoding, flat binary ORG handling, NASM local-label resolution, BSS behavior, and cross-section address folding.

## Integration Points
`bin_test.sh` assembles it with `-f bin` and compares against `bintest.hex`.

## Risks
BSS references in a raw binary must resolve addresses without emitting BSS data. Pointer words to text/data/BSS labels are sensitive to section ordering and ORG.

## Test/Build Signals
A passing test emits bytes matching `bintest.hex`.
