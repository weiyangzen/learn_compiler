# Research: sources/valgrind/exp-bbv/tests/ppc32-linux/million.S

## Purpose
PPC32 Linux assembly instruction-count fixture calibrated to one million instructions.

## Important APIs/Data Structures
Exports `_start`. Register `15` carries the loop counter loaded from immediate `499997` using high/low relocations. Exit uses syscall number `1` in `r0` and status in `r3`.

## Control Flow
The program executes an initial `nop`, loads the counter, runs a two-instruction decrement/branch loop, then performs a raw `sc` exit with status zero.

## Dependencies
Depends on PPC32 assembler relocations, Linux PPC syscall convention, and freestanding no-libc linkage.

## Integration Points
Built as `million` by the PPC32 exp-bbv makefile and validated by `.vgtest` and expected post-output files.

## Risks
The loop count and padding are part of the expected instruction total. Toolchain-inserted stubs or changed link flags would invalidate the count.

## Test/Build Signals
Expected signal is silent zero exit and exp-bbv instruction totals matching `3 + 499997*2 + 3`.
