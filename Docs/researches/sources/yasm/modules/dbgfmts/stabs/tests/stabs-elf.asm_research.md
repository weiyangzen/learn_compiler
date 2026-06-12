# Research: sources/yasm/modules/dbgfmts/stabs/tests/stabs-elf.asm

## Purpose
This is a 32-bit ELF assembly fixture for STABS debug output. It defines text, data, BSS, common, global, local, and external symbols to exercise symbol and line debug emission.

## Important APIs/Data Structures
Assembler-level entities include `[BITS 32]`, `[GLOBAL]`, `[EXTERN]`, `[COMMON]`, sections `.text`, `.data`, `.bss`, functions `lrotate` and `greet`, labels `asmstr`, `printfstr`, `localptr`, `textptr`, `selfptr`, `integer`, and `localint`. It uses relocations from text to data/BSS/common/external symbols and from data back to text/data/BSS.

## Control Flow
`lrotate` sets up a frame, rotates `eax` in a NASM local-label loop, and returns. `greet` increments a BSS integer, stores it, pushes arguments, calls external `printf`, and returns. Data records provide strings and pointers; BSS reserves storage.

## Dependencies
The fixture depends on x86 32-bit instruction support, ELF object output, NASM syntax, common/global/external symbol handling, and STABS debug generation via the test script.

## Integration Points
It is assembled by `stabs_test.sh` using `-f elf -g stabs`. The expected `stabs-elf.hex` output validates the combined ELF object and generated `.stab`/`.stabstr` sections.

## Risks
The test relies on the STABS backend's heuristic function-label detection, especially simple labels like `lrotate` and `greet`. Changes to symbol ordering, relocation ordering, or section layout can alter expected object bytes.

## Test/Build Signals
The test passes when assembly succeeds and the output matches `stabs-elf.hex`.
