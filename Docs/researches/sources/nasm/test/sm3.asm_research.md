# Research: sources/nasm/test/sm3.asm

## Purpose
32-bit SM3 vector crypto instruction coverage for vsm3rnds2, vsm3msg1, and vsm3msg2.

## Important APIs/Data Structures
Uses BITS 32, XMM operands, and an immediate operand for vsm3rnds2.

## Control Flow
Straight-line assembly validates recognition and encoding of three SM3 instructions.

## Dependencies
Depends on NASM built-in parser, preprocessor, instruction tables, and output backends named by test metadata; no runtime library dependency is present.

## Integration Points
Integrated through NASM test metadata comments or paired Travis JSON descriptors that invoke nasm and compare stdout, stderr, or produced binary/object files.

## Risks
New instruction-table aliases or operand-type changes could break exact encodings.

## Test/Build Signals
Metadata assembles to ELF object and expects clean stdout/stderr plus object output.
