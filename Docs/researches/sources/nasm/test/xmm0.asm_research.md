# Research: sources/nasm/test/xmm0.asm

## Purpose
Implicit XMM0 operand regression for instructions where XMM0 can be omitted.

## Important APIs/Data Structures
Uses blendvpd, blendvps, pblendvb, sha256rnds2 in explicit three-operand and implicit-XMM0 two-operand forms.

## Control Flow
Pairs each explicit form with the corresponding implicit form in BITS 32.

## Dependencies
Depends on NASM built-in parser, preprocessor, instruction tables, and output backends named by test metadata; no runtime library dependency is present.

## Integration Points
Integrated through NASM test metadata comments or paired Travis JSON descriptors that invoke nasm and compare stdout, stderr, or produced binary/object files.

## Risks
Operand matcher must insert implicit xmm0 without requiring a visible operand declaration.

## Test/Build Signals
Successful assembly confirms implicit operand recognition for all listed mnemonics.
