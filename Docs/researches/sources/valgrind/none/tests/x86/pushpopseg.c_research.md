# Research: sources/valgrind/none/tests/x86/pushpopseg.c

## Purpose

`pushpopseg.c` tests pushing and popping the `%fs` segment register in word and long forms. It observes stack-pointer deltas and segment-register restoration around `pushw/popw` and `pushl/popl` segment operations.

## Important APIs/Data Structures

The file defines only `main`, using local variables `sp1`, `sp2`, `sp3`, `fs1`, and `fs2`. Inline assembly writes `fs1` to `%fs`, samples `%esp`, pushes and pops `%fs`, samples `%esp` again, and reads `%fs` back.

## Control Flow

`main` runs two inline assembly blocks. The first uses `pushw %fs` and `popw %fs`; the second uses `pushl %fs` and `popl %fs`. After each block, it prints stack-pointer changes and the expected segment selector value.

## Dependencies

The source depends on `<stdio.h>`, `<stdlib.h>`, GCC inline assembly, IA-32 segment-register instructions, and a runtime where writing selector `0x0003` to `%fs` is permitted or handled by the test harness.

## Integration Points

It integrates with Valgrind's x86 segment-register state model and stack effects for segment push/pop instructions. The test is concerned with operand-size behavior as well as selector restoration.

## Risks

The main risk is environment sensitivity: loading `%fs` with a selector may fault on some OS/runtime configurations. There is also a source-level oddity where the printed "fs after push and pop" uses `fs1` rather than `fs2`, so the output confirms the intended value more than the actual readback variable.

## Test/Build Signals

Good signals are successful 32-bit assembly and two groups of stack delta prints. The push deltas should differ between word and long forms, and execution should not fault when the harness expects the selector operation to succeed.
