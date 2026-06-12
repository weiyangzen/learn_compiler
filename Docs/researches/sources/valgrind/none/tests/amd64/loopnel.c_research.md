# Research: sources/valgrind/none/tests/amd64/loopnel.c

## Purpose

This compact test targets the address-size/operand spelling behavior of `loopnel` on amd64. It checks that the long-form conditional loop decrements and tests the intended counter width.

## Important APIs/Data Structures

The program uses two local `long` variables, `rcx` initialized to `0x200000005UL` and `rax` initialized to `5UL`. The inline assembly uses `"+a"(rax)` and `"+c"(rcx)` constraints so `%rax` and `%rcx` are both inputs and outputs.

The instruction sequence is `1: addq $1, %0; loopnel 1b`, with `"cc"` clobbered to reflect flag/control effects.

## Control Flow

`main` enters inline assembly, increments `%rax` once per iteration, and branches backward while `loopnel` permits. After the instruction finishes, it prints the final `rax` and `rcx` values.

## Dependencies

The file depends on `<stdio.h>`, GCC-compatible extended inline assembly, amd64 register constraints, and assembler support for the `loopnel` mnemonic.

## Integration Points

It integrates with Valgrind's amd64 instruction tests as a narrow regression case for `loopne` with a long suffix. The chosen initial RCX value has high bits set, making it useful for distinguishing 32-bit ECX loop behavior from full 64-bit RCX behavior.

## Risks

The main risk is incorrect counter width or suffix decoding. If a translator treats the loop as ECX-based when it should use RCX, or vice versa, the final `rax`/`rcx` pair changes dramatically. Since the loop can run many iterations if decoded unexpectedly, test runtime is also a signal.

## Test/Build Signals

A passing run prints one deterministic pair of decimal `long` values. Build failure suggests assembler mnemonic incompatibility; runtime mismatch suggests `loopnel` decoding, counter decrement, or branch-condition handling problems.
