# Research: sources/nasm/test/vtern.asm

## Purpose
vtern macro package regression for boolean-expression immediates in ternary logic instructions.

## Important APIs/Data Structures
%use vtern, vptermlogd, vpternlogq, zmm operands, and expressions such as (A|b)&C.

## Control Flow
The vtern package expands boolean expressions into immediate operands during preprocessing, then NASM encodes the ternlog instruction.

## Dependencies
Depends on NASM standard macro package vtern plus AVX-512 ternary logic instruction support.

## Integration Points
Integrated through NASM test metadata comments or paired Travis JSON descriptors that invoke nasm and compare stdout, stderr, or produced binary/object files.

## Risks
Case-sensitive variable mapping A/B/C and expression precedence are the core risk areas.

## Test/Build Signals
Successful assembly confirms macro expansion produces legal immediates.
