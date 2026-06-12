# Research: sources/valgrind/memcheck/tests/amd64/xor-undef-amd64.c

## Purpose
This test verifies that XORing a register or vector with itself is recognized as producing defined zero, while XORing two undefined inputs remains undefined.

## Important APIs/Data Structures
It uses a 48-byte uninitialized heap block, macro `JZ_NEXT`, and inline assembly for integer `xorq`, MMX `pxor`, SSE `xorps`, SSE2 `pxor`, and `xorpd`.

## Control Flow
For each instruction family, `main` prints a "Complain" case using two undefined inputs and a "No complain" case using self-XOR. It then forces a conditional branch or arithmetic use to trigger or avoid Memcheck diagnostics.

## Dependencies
It depends on amd64 integer/MMX/SSE/SSE2 assembly, `malloc`, `free`, and `assert`.

## Integration Points
Built by `amd64/Makefile.am` as `xor-undef-amd64` with OS-specific expected stderr variants. It tests Memcheck definedness simplification for common zeroing idioms.

## Risks
The test intentionally uses uninitialized heap memory. The exact branch encoding `jz next-insn` is used to produce a minimal conditional use and should not be replaced casually.

## Test/Build Signals
Expected stdout labels each case; stderr should contain warnings for "Complain" cases and not for self-XOR cases.
