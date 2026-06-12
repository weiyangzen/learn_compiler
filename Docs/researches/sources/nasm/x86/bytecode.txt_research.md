# Research: sources/nasm/x86/bytecode.txt

## Purpose
This document is the authoritative specification for NASM's generated x86 instruction bytecode stream produced by `x86/insns.pl` and consumed by assembler/disassembler code.

## Important APIs/Data Structures
It defines octal bytecode values for literal bytes, operand-number escapes, immediate encodings, ModRM/SIB fields, VEX/XOP/EVEX/REX2 prefix payloads, operand/address-size controls, REP/LOCK/HLE markers, VSIB markers, jump relaxation markers, and map selectors. It also documents operand encoding slot letters such as `r`, `m`, `v`, `i`, and `j`.

## Control Flow
The file is descriptive rather than executable. It first explains bytecode stability and update obligations, then maps encoding slot syntax to meanings, and finally lists bytecode ranges and special sequences in order.

## Dependencies
It explicitly depends on coordinated behavior in `x86/insns.pl`, `asm/assemble.c`, and `disasm/disasm.c`. The instruction source `x86/insns.dat` uses the mnemonic syntax documented here.

## Integration Points
Maintainers use this file when changing instruction encoding bytecodes. `insns.pl` must generate streams compatible with this document, and assembler/disassembler consumers must interpret them consistently.

## Risks
The document warns bytecodes are not stable, but stale documentation creates high risk because several generated and handwritten consumers must change together. Operand-number escape semantics only encode two bits directly, so instructions with operands 4+ are especially easy to mishandle.

## Test/Build Signals
Useful signals are successful regeneration of `x86/insnsb.c`, assembler/disassembler tests for affected opcodes, and no mismatches in bytecode frequency/comment output after intentional updates.
