# Research: sources/valgrind/none/tests/x86/smc1.c

## Purpose

`smc1.c` tests Valgrind's ability to detect writes to already-translated code and discard stale translations. It constructs a tiny self-modifying code buffer that alternates calls to two C functions.

## Important APIs/Data Structures

The file defines `typedef unsigned int Addr`, `typedef unsigned char UChar`, functions `p(int)`, `q(int)`, `set_dest(Addr dest)`, `dd`, `cc`, `bb`, `aa`, `diversion`, and static buffer `code[10]`. `set_dest` writes machine code bytes for `push imm32; ret` into `code`.

## Control Flow

`main` loops over even values from 0 to 8. For each pair, it rewrites `code` to push the address of `p`, calls `aa(i)`, rewrites `code` to push the address of `q`, and calls `aa(i+1)`. The call chain `aa -> bb -> cc -> dd -> code` forces an indirect branch so VEX cannot chase and merge the generated code directly.

## Dependencies

The source depends on `<stdio.h>`, IA-32 instruction encoding, executable data or a test environment that permits executing `code`, and pointer-to-integer casts through `Addr`. It assumes 32-bit addresses because `Addr` is `unsigned int` and `push imm32` is emitted.

## Integration Points

It integrates with Valgrind's self-modifying-code invalidation logic, translation-cache management, and indirect branch handling. Correct behavior alternates between `p` and `q`; stale translations repeatedly call the old destination.

## Risks

Risks include non-executable data memory on modern systems, pointer truncation on non-32-bit builds, instruction-cache coherence assumptions, and optimizer interference if the call chain is inlined. The noinline attributes and indirect call are designed to reduce those risks.

## Test/Build Signals

Correct output alternates `in p 0`, `in q 1`, through `in p 8`, `in q 9`. A stale-translation failure prints repeated `in p` lines for both even and odd calls.
