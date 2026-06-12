# Research: sources/nasm/test/segover.asm

## Purpose
Positive/diagnostic probe for segment overrides and branch encodings in 64-bit mode, including r15/r31 memory operands and strict near jumps.

## Important APIs/Data Structures
Uses ES/FS/DS/CS prefixes, memory operands, conditional and unconditional jumps, REX-prefixed byte, HLT, and UDB.

## Control Flow
Instructions are assembled sequentially through labels foo and bar; no macro logic is present.

## Dependencies
Depends on NASM built-in parser, preprocessor, instruction tables, and output backends named by test metadata; no runtime library dependency is present.

## Integration Points
Integrated through NASM test metadata comments or paired Travis JSON descriptors that invoke nasm and compare stdout, stderr, or produced binary/object files.

## Risks
Extended register parsing and segment-prefix legality vary by mode, so changes in register tables may alter warnings/errors.

## Test/Build Signals
Assembly should expose stable encoding/diagnostic behavior for segment override handling.
