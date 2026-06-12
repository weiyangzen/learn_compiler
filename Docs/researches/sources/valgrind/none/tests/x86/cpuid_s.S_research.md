# Research: sources/valgrind/none/tests/x86/cpuid_s.S

## Purpose
This assembly file implements the CPUID helper functions used by the C driver. It queries CPUID leaves 0 and 1 and writes EAX, EBX, ECX, and EDX to a caller-provided buffer.

## Important APIs/Data Structures
The exported symbols are `get_cpuid0` and `get_cpuid1`, decorated through `VG_SYM_ASM`. Each function accepts one stack argument: a pointer to at least four 32-bit words. No local data structures are allocated beyond the stack frame and saved registers.

## Control Flow
Each helper builds an `ebp` frame, reads the buffer pointer from `8(%ebp)`, saves `edi`, `eax`, `ebx`, `ecx`, and `edx`, moves the buffer pointer into `edi`, loads the CPUID leaf into `eax`, executes `cpuid`, stores the four result registers to offsets 0, 4, 8, and 12, restores registers, tears down the frame, and returns.

## Dependencies
The source includes `tests/asm.h` for symbol decoration and platform macros. It depends on GNU assembler syntax, 32-bit x86 calling conventions, and the `cpuid` instruction. It also emits `.note.GNU-stack` except on Darwin.

## Integration Points
The functions are linked with `cpuid_c.c`. They provide the architecture-specific boundary between the C test harness and the CPUID instruction that Valgrind may virtualize or filter.

## Risks
The helpers preserve all general-purpose registers they use, including `ebx`, which matters for some ABIs. The implementation is fixed to 32-bit x86 stack calling conventions; it is not a generic x86_64 implementation. Buffer validation is left to the caller.

## Test/Build Signals
Assembler success requires the expected Valgrind test macros and 32-bit x86 assembler mode. Runtime success is visible through the C driver printing two complete CPUID result records.
