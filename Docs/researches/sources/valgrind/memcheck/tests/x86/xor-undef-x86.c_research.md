# Research: sources/valgrind/memcheck/tests/x86/xor-undef-x86.c

## Purpose
This test checks that XORing a register/vector with itself produces defined zero, while XORing unrelated undefined values propagates undefinedness.

## Important APIs and Data Structures
It defines `JZ_NEXT` as raw bytes for a zero-displacement `jz`, allocates an uninitialised 48-byte buffer, and uses inline assembly for integer `xorl`, MMX `pxor`, and SSE `xorps` cases. SSE2 `pxor` and `xorpd` cases are present but disabled with `#if 0`.

## Control Flow
`main` prints labels for complain/no-complain scenarios, executes assembly that either XORs two undefined values or a value with itself, then consumes resulting condition codes via `jz`. It frees the buffer and exits.

## Dependencies
It depends on x86, MMX, and SSE instruction support plus Memcheck's undefinedness rules for self-XOR idioms.

## Integration Points
Expected stdout and stderr files validate both labels and Memcheck diagnostics. The test protects optimization rules that recognize self-XOR as defined zero.

## Risks
Using raw jump bytes and undefined heap data is intentionally low-level and compiler-sensitive. Disabled SSE2 sections indicate incomplete or historically problematic coverage.

## Test/Build Signals
Passing behavior has Memcheck complaints for the `Complain` sections and no complaints for the corresponding self-XOR sections.
