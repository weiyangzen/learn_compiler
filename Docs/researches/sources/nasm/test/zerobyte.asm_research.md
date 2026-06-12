# Research: sources/nasm/test/zerobyte.asm

## Purpose
Encoding regression for zero-byte/short instruction length accounting and system instruction operand forms in 64-bit mode.

## Important APIs/Data Structures
Uses MOV eax,bar-foo, labels foo/bar, ADD al,r10b, LLDT, LTR, SLDT, STR, VERR, and VERW with AX/R8 and memory/register operands.

## Control Flow
Computes label distance around a REX byte instruction, then emits descriptor-table instructions with varied operand sizes.

## Dependencies
Depends on NASM built-in parser, preprocessor, instruction tables, and output backends named by test metadata; no runtime library dependency is present.

## Integration Points
Integrated through NASM test metadata comments or paired Travis JSON descriptors that invoke nasm and compare stdout, stderr, or produced binary/object files.

## Risks
Incorrect length accounting around extended byte registers would change bar-foo; system instruction operand-size inference is also fragile.

## Test/Build Signals
Flat binary output should preserve the expected label-distance value and instruction encodings.
