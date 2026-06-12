# Research: sources/valgrind/none/tests/x86/cmpxchg8b.c

## Purpose
This regression test validates `cmpxchg8b` on a 64-bit memory operand. It checks both the successful compare-exchange path and failure paths where either the low or high expected word differs.

## Important APIs/Data Structures
Global `m64` is the 64-bit memory operand. Globals `eax`, `ebx`, `ecx`, `edx`, and `zout` model architectural inputs and outputs. The assembly function `foo` saves caller registers, loads those globals into registers, executes `cmpxchg8b m64`, writes register outputs back, captures flags through `pushfl`, restores registers, and returns.

## Control Flow
`main` sets the globals for four scenarios, calls `foo`, and prints the resulting registers, low flags, and `m64`. The first case should exchange because `edx:eax` matches `m64`; the remaining cases cover low mismatch, high mismatch, and total mismatch behavior.

## Dependencies
The file includes `tests/asm.h` for `VG_SYM` symbol decoration and `<stdio.h>` for output. It depends on 32-bit x86 assembly, `cmpxchg8b`, `pushfl`/`popl`, and exact global symbol references from inline top-level assembly.

## Integration Points
The test is a standalone executable for Valgrind's x86 CPU semantics. It exercises atomic compare-exchange lifting, 64-bit memory read/write ordering, register side effects, and ZF reporting.

## Risks
The instruction requires CPU support for `cmpxchg8b`; very old or non-x86 environments cannot run it. Since globals are used as register transfer slots, symbol naming must match the platform decoration macros. Incorrect flag masking in consumers could hide non-ZF differences, but the test still prints low flag bits.

## Test/Build Signals
Successful output shows the successful case replacing `m64` with `ecx:ebx` and setting the expected zero flag, while failed cases leave `m64` unchanged and load `edx:eax` from memory. Build failures usually indicate assembler or symbol-decoration incompatibility.
