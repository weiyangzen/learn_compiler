# Research: sources/valgrind/memcheck/tests/x86-linux/int3-x86.c

## Purpose

`int3-x86.c` tests x86 `int $3` trap delivery under Valgrind. It verifies that the signal context instruction pointer points to the byte after the one-byte `int3` instruction.

## Important APIs/Data Structures

Important elements are global `eip_at_sig`, `int_handler()`, `register_handler()`, `sigaction`, `ucontext_t`, `mcontext_t`, `REG_EIP`, and inline assembly that labels `zz_int` and executes `int $3`.

## Control Flow

`main()` registers a `SIGTRAP` handler, uses inline assembly to store the address of the `int $3` instruction in `intaddr`, and triggers the trap. The handler extracts `EIP` from the ucontext and stores it. After returning, `main()` prints `PASS` if `eip_at_sig == intaddr + 1`, otherwise `FAIL`.

## Dependencies

It depends on GNU extensions (`_GNU_SOURCE`), Linux x86 signal context layout, inline x86 assembly, and a non-PIE build as specified in the local Makefile.

## Integration Points

The Makefile builds it as `int3-x86` with `@LDFLAG_NO_PIE@` and distributes an expected stdout file. It validates Valgrind's x86 signal/trap PC semantics.

## Risks

This is strictly 32-bit x86-specific because it reads `REG_EIP`. PIE, different signal ABI, or compiler changes to inline assembly constraints can break the address comparison.

## Test/Build Signals

Success prints `main`, `in int_handler, EIP is ...`, and `PASS`. A `FAIL` indicates trap PC adjustment or context extraction changed.
