# Research: sources/valgrind/none/tests/x86/movx.c

## Purpose

`movx.c` tests x86 zero-extension and sign-extension move instructions. It checks how byte-to-word, byte-to-dword, word-to-dword, signed, and unsigned variants affect the destination register while preserving or replacing upper bits as defined.

## Important APIs/Data Structures

The file defines twelve static helper functions: `movzbw_1`, `movzbw_2`, `movzbl_1`, `movzbl_2`, `movzwl_1`, `movzwl_2`, `movsbw_1`, `movsbw_2`, `movsbl_1`, `movsbl_2`, `movswl_1`, and `movswl_2`. Each returns an `int` result captured from `%eax`.

## Control Flow

Each helper seeds `%eax` with `0x12345678`, writes either a low byte or word value, executes one `movzx` or `movsx` variant, then moves `%eax` into a C result. `main` calls all helpers and prints one hex result per instruction/input combination.

## Dependencies

The file depends on `<stdio.h>`, GCC inline assembly, IA-32 register syntax, and assembler support for `movzbw`, `movzbl`, `movzwl`, `movsbw`, `movsbl`, and `movswl`.

## Integration Points

It integrates with Valgrind's x86 decoder and partial-register modeling. The word-destination forms are particularly useful because writing `%ax` should not necessarily clear the upper 16 bits of `%eax`, unlike dword-destination forms.

## Risks

Risks include confusing sign and zero extension, incorrectly clearing high `%eax` bits for word-destination forms, and mishandling negative byte/word inputs like `0x99` and `0x9999`. Compiler optimization risk is low because each helper uses volatile inline assembly and returns a captured value.

## Test/Build Signals

Good signals are successful compilation and twelve deterministic output lines. Expected patterns should distinguish low-16-bit updates from full-32-bit zero/sign-extended results.
