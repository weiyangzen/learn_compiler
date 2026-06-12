# Research: sources/nasm/test/splitea.asm

## Purpose
Effective-address parser regression comparing bracket expressions using plus signs with equivalent comma-separated base/index syntax.

## Important APIs/Data Structures
Uses BITS 32 and MOV eax,[...] forms with base, index, scale, and displacement variants.

## Control Flow
Straight-line assembly emits two equivalent groups of memory operands.

## Dependencies
Depends on NASM built-in parser, preprocessor, instruction tables, and output backends named by test metadata; no runtime library dependency is present.

## Integration Points
Integrated through NASM test metadata comments or paired Travis JSON descriptors that invoke nasm and compare stdout, stderr, or produced binary/object files.

## Risks
Expression parser normalization can accidentally treat comma EA syntax differently from plus syntax.

## Test/Build Signals
Successful binary/object encoding equality is the relevant test signal.
