# Research: sources/valgrind/none/tests/amd64/fcmovnu.c

## Purpose

This file is a focused x87 `fcmovnu` test. It verifies that the conditional floating-point move on "not unordered" behaves correctly after arithmetic sets processor flags.

## Important APIs/Data Structures

- Global `double zzz` holds the observable floating-point result before and after inline assembly.
- `main()` initializes `zzz`, prints it, executes an x87 assembly sequence, stores the resulting top-of-stack value back to `zzz`, prints again, and returns.

## Control Flow

`main()` sets `zzz` to `1.234` and prints it. The assembly initializes the FPU, pushes `pi` and `log2(e)` onto the x87 stack, saves `%r15`, clears `%r15`, performs `add %r15,%r15` to establish condition flags, executes `fcmovnu %st(1), %st(0)`, stores `%st(0)` into `zzz`, reinitializes the FPU, restores `%r15`, and returns to C for the final print.

## Dependencies

- Includes `<stdio.h>`.
- Requires GNU inline assembly, amd64 `%r15`, and x87 FPU support.
- Uses x87 instructions `finit`, `fldpi`, `fldl2e`, `fcmovnu`, and `fstl`.

## Integration Points

- Standalone amd64/x87 instruction test.
- Targets Valgrind's x87 conditional move decoding and the interaction between integer flags and x87 conditional move selection.
- The observable integration surface is the two printed `zzz` values.

## Risks

- The test depends on flag state from `add %r15,%r15`; any translation error in integer flags can affect the x87 result.
- x87 stack ordering is subtle; changing the `fld*` order changes which constant is selected.
- Floating-point formatting can vary slightly by libc, though the tested constants are stable enough for normal expected-output use.

## Test/Build Signals

- Build signal: compiler accepts amd64 inline assembly with x87 instructions.
- Runtime signal: stdout prints an initial `zzz = 1.234000`-style line and then a line reflecting the selected x87 constant.
- Failure signal: illegal instruction, FPU stack fault, or unchanged/unexpected second value indicates `fcmovnu` or flag interaction trouble.
