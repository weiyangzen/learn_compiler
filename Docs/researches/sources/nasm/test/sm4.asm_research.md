# Research: sources/nasm/test/sm4.asm

## Purpose
32-bit SM4 vector crypto instruction coverage for vsm4rnds4 and vsm4key4 across XMM/YMM register and memory forms.

## Important APIs/Data Structures
Uses BITS 32, XMM/YMM operands, and memory addressing through eax/ebx.

## Control Flow
Straight-line assembly groups round and key instructions, then repeats coverage for 128-bit and 256-bit vector widths.

## Dependencies
Depends on NASM built-in parser, preprocessor, instruction tables, and output backends named by test metadata; no runtime library dependency is present.

## Integration Points
Integrated through NASM test metadata comments or paired Travis JSON descriptors that invoke nasm and compare stdout, stderr, or produced binary/object files.

## Risks
Operand-size and vector-width constraints are the primary regression surface.

## Test/Build Signals
Metadata assembles to ELF object and expects stable object bytes and diagnostics.
