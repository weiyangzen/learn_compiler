# Research: sources/yasm/modules/objfmts/elf/tests/amd64/elf-rip.asm

## Purpose
This assembly fixture tests AMD64 ELF handling of RIP-relative references and calls to external symbols.

## Important APIs/Data Structures
The source uses NASM-style directives `[bits 64]` and `[extern sym]`. Instructions include memory operands `[rip]`, `[rip+2]`, `[rip+sym]`, `[sym wrt rip]`, and `call sym`.

## Control Flow
The fixture has straight-line code only. Its value is in the expression forms attached to instruction operands, not runtime branching.

## Dependencies
The test depends on the AMD64 architecture parser, the ELF object format, special WRT handling for RIP-relative references, and relocation generation for the external symbol `sym`.

## Integration Points
It exercises `elf-objfmt.c` expression-to-relocation handling and the AMD64 handler's PC-relative relocation mapping. It is distributed and tested through `tests/amd64/Makefile.inc` and `elf_amd64_test.sh`.

## Risks
RIP-relative operands combine current-position adjustment, external symbols, and relocation size selection. Incorrect handling can produce wrong addends or relocation types while still assembling successfully.

## Test/Build Signals
The expected signal is a byte-for-byte match against `elf-rip.hex` when the AMD64 ELF test script runs with `-m amd64 -f elf`.
