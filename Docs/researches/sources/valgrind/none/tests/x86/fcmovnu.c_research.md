# Research: sources/valgrind/none/tests/x86/fcmovnu.c

## Purpose
This file tests the x87 `fcmovnu` conditional move instruction. It verifies that the instruction observes unordered-condition state through EFLAGS and moves the expected x87 stack value.

## Important APIs/Data Structures
The only global data item is `double zzz`, used as the visible output slot. `main` initializes and prints it, runs the inline assembly sequence, then prints it again.

## Control Flow
`main` stores `1.234` into `zzz`, prints it, initializes the x87 unit, pushes `pi` and `log2(e)` onto the x87 stack, saves `esi`, sets `esi` to zero, executes `add %esi,%esi` to establish flags, emits `fcmovnu %st(1), %st(0)`, stores `st(0)` into `zzz`, reinitializes the FPU, restores `esi`, and prints the final value.

## Dependencies
The file includes `tests/asm.h` for symbol decoration and `<stdio.h>` for output. It depends on x87 conditional move support, GCC inline assembly, and correct flag transfer into the floating conditional move.

## Integration Points
This is a standalone Valgrind x86 floating-point regression test. It intersects integer EFLAGS modeling with x87 stack and conditional-move semantics.

## Risks
`fcmovnu` is not available on all ancient x86 CPUs. The test assumes the preceding integer `add` creates the desired condition-code state and that Valgrind preserves it until the x87 conditional move. Any symbol decoration mismatch breaks the `fstl` global store.

## Test/Build Signals
Successful execution prints the initial `zzz` and a deterministic final x87 constant value. If the final value remains unchanged or is the wrong x87 stack element, the conditional move or flag dependency is suspect.
