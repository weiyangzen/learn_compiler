# Research: sources/valgrind/none/tests/s390x/stmg.c

## Purpose
Tests `stmg` store-multiple-64-bit-register behavior for both non-wrapping register ranges and ranges that wrap through register 15 to register 0. It validates memory layout by printing stored bytes.

## Important APIs/Data Structures
`union words` provides byte and unsigned-long views of 40-byte buffers. `stmg_no_wrap()` binds values to r5..r7 and stores them. `stmg_wrap()` binds values to r0..r2 and includes r15 in the stored range while preserving stack-pointer effects.

## Control Flow
`main()` runs the no-wrap case, prints a newline, runs the wrap case, and prints another newline. Each helper writes the full buffer to stdout with `fwrite`.

## Dependencies
Uses `<stdio.h>`, register variables bound to specific general registers, and inline s390x `stmg`. No local headers are used.

## Integration Points
Covers multi-register store semantics in the s390x none tests, especially the register-range wraparound case that is easy for decoders or IR lowering to mishandle.

## Risks
Binding r15 is delicate because it is the stack pointer; the source compensates with a saved `sp` output and XOR repair. Compiler register allocation changes can make this test fragile.

## Test/Build Signals
Passing output is exact byte text from the two stored buffers. Mismatches indicate incorrect register ordering, wraparound handling, or memory-store width.
