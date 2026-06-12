# Research: sources/nasm/test/timesneg.asm

## Purpose
Negative TIMES count regression for both byte emission and incbin repetition.

## Important APIs/Data Structures
Uses BITS 32, times -1 db 0, and times -1 incbin.

## Control Flow
Assembler immediately evaluates negative repeat counts and should reject them.

## Dependencies
Depends on TIMES expression validation and INCBIN handling.

## Integration Points
Integrated through NASM test metadata comments or paired Travis JSON descriptors that invoke nasm and compare stdout, stderr, or produced binary/object files.

## Risks
One negative form might be rejected earlier than the other, altering diagnostics.

## Test/Build Signals
Expected signal is failure diagnostics for invalid negative repeat counts.
