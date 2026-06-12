# Research: sources/valgrind/exp-bbv/tests/arm-linux/million.S

## Purpose
Minimal ARM Linux assembly program designed to execute exactly about one million instructions for exp-bbv validation.

## Important APIs/Data Structures
The only exported symbol is `_start`. A literal word `count` stores loop count `333332`. The program uses raw syscall exit number `1` through `swi 0x0`.

## Control Flow
`_start` loads `count` into `r2`, decrements it in `big_loop`, compares against zero, and branches until finished. It then sets return code zero in `r0`, loads `SYSCALL_EXIT` into `r7`, and traps to the kernel.

## Dependencies
Depends on ARM Linux syscall ABI and a freestanding assembler/linker setup. It does not use libc, stack setup, or external symbols.

## Integration Points
The architecture test makefile builds this fixture and exp-bbv `.vgtest` files compare the generated basic-block vector/post output against expected instruction totals.

## Risks
Any assembler optimization, added padding, or changed loop count changes the one-million-instruction invariant. Porting to a different ARM syscall ABI or mode would require revisiting the exit sequence.

## Test/Build Signals
Expected behavior is silent exit status zero and exp-bbv totals matching the comment formula `1 + 333332*3 + 2`.
