# Research: sources/valgrind/none/tests/x86/lzcnt32.c

## Purpose

`lzcnt32.c` tests `lzcntl` and `lzcntw` result and flag behavior. It exercises leading-zero-count semantics across a deterministic sequence of 32-bit inputs, including the terminal zero case.

## Important APIs/Data Structures

The file defines `ULong` and `UInt`, plus noinline helpers `do_lzcnt32(UInt *flags, UInt *res, UInt arg)` and `do_lzcnt16(UInt *flags, UInt *res, UInt arg)`. Each helper uses a three-word local `block` to hold input, result, and captured flags.

## Control Flow

Each helper initializes `%esi`, executes `lzcntl` or `lzcntw` from memory into `%esi/%si`, stores the result, captures `EFLAGS` with `pushfl; popl`, and masks flags with `0x8d5`. `main` iterates a deterministic recurrence from `0xFEDC1928` down to zero for both instruction widths and prints result/flag pairs.

## Dependencies

The source depends on `<stdio.h>`, GCC inline assembly, assembler support for `lzcnt`, and hardware or Valgrind support for the instruction. It uses `%esi`, condition codes, and memory clobbers explicitly.

## Integration Points

It integrates with Valgrind's x86 decoder for the BMI/ABM-style `lzcnt` encoding and with flag modeling for CF/ZF/SF/OF/PF/AF mask bits. It is useful because `lzcnt` shares encodings with `bsr` on older CPUs, making feature handling important.

## Risks

The main risks are confusing `lzcnt` with `bsr`, failing the zero-input special case, preserving or clearing the high half of `%esi` incorrectly for `lzcntw`, and inaccurate flag masks. Host feature availability can affect native execution outside Valgrind.

## Test/Build Signals

Good signals are successful compilation with assembler support and deterministic `lzcntl`/`lzcntw` output lines through the zero input. Flag outputs should be masked to `0x8d5` and stable across runs.
