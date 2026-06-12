# Research: sources/valgrind/none/tests/amd64/jrcxz.c

## Purpose

This C test validates amd64 `jrcxz` and `jecxz` loop-exit behavior under Valgrind. It uses hand-written assembly routines that decrement RCX/ECX and jump when the counter becomes zero, then prints the accumulated result.

## Important APIs/Data Structures

The file defines `ULong` and `UInt` aliases plus four globals: `arg64`, `res64`, `arg32`, and `res32`. The externally declared assembly functions `foo64` and `foo32` are defined with file-scope `asm` blocks.

`foo64` loads `arg64` into `%rcx`, repeatedly adds `177` to `%rax`, decrements `%rcx`, exits via `jrcxz`, and stores `%rax` to `res64`. `foo32` mirrors this with `%ecx`, `decl`, `jecxz`, and a 32-bit result store.

## Control Flow

`main` sets the 64-bit counter to `100`, calls `foo64`, and prints `res64`. It then sets the 32-bit counter to `1234`, calls `foo32`, and prints `res32`. Each assembly function preserves `%rcx` with push/pop, loops until the relevant counter width reaches zero, and then returns.

## Dependencies

The test depends on `<stdio.h>`, GNU C file-scope assembly, amd64 assembly syntax, and linker-visible globals referenced from assembly. It assumes the build target supports `jrcxz` and `jecxz`.

## Integration Points

The program integrates with Valgrind's `none/tests/amd64` executable tests and its expected stdout file. It specifically checks decoder and control-flow translation for counter-width-sensitive jump instructions.

## Risks

The key risk is confusing the 64-bit `jrcxz` counter with the 32-bit `jecxz` counter or mishandling `%rcx` preservation. Since the loop body uses a fixed increment, an off-by-one in branch placement changes the printed arithmetic result. Inline assembly references to globals also require compatible relocation behavior from the toolchain.

## Test/Build Signals

A passing run prints two deterministic integers: `100 * 177` for the 64-bit path and `1234 * 177` for the 32-bit path. Build failures would likely indicate assembler or relocation issues; runtime mismatches indicate branch-condition or counter-width translation bugs.
