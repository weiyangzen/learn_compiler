# Research: sources/nasm/test/vgather.asm

## Purpose
64-bit VGATHER addressing regression for vector-indexed memory operands with XMM/YMM indices, base registers, and scale factors 1/2/4/8.

## Important APIs/Data Structures
Uses vgatherdpd and vgatherqpd, XMM/YMM destination/mask registers, vector registers inside effective addresses, RCX base, and scale syntax.

## Control Flow
Enumerates base+index, index-only, and index+base orderings for multiple scales and vector widths.

## Dependencies
Depends on NASM built-in parser, preprocessor, instruction tables, and output backends named by test metadata; no runtime library dependency is present.

## Integration Points
Integrated through NASM test metadata comments or paired Travis JSON descriptors that invoke nasm and compare stdout, stderr, or produced binary/object files.

## Risks
Vector index effective-address syntax is uncommon and can be broken by generic EA parser changes.

## Test/Build Signals
Successful assembly with stable encodings indicates the gather operand parser remains intact.
