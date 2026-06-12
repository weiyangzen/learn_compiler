# Research: sources/valgrind/none/tests/amd64/x87trigOOR.c

## Purpose
This test validates x87 trigonometric instruction behavior around the out-of-range boundary. It covers `fsin`, `fcos`, `fsincos`, and `fptan`, especially status-word C2 handling for arguments near `2^63`.

## Important APIs/Data Structures
`Res` stores the input argument, two popped x87 stack values, and the x87 status word. `do_fsin`, `do_fcos`, `do_fsincos`, and `do_fptan` initialize the x87 unit, push `pi` and the argument, execute the instruction, capture `fstsw`, pop outputs, and reset the FPU. `try()` masks the status word to C2 and prints the result tuple.

## Control Flow
`main()` defines `limit = 2^63`, iterates over the four instruction helpers, runs normal small inputs, positive near/outside-limit inputs, and negative near/outside-limit inputs, with blank lines separating groups.

## Dependencies
The file uses standard C headers, GCC inline assembly, and x87 FPU instructions. The comment notes it is compiled for both 32-bit and 64-bit tests, so assembly avoids 64-bit-only register assumptions except clobber syntax accepted by the build.

## Integration Points
The amd64 makefile distributes `x87trigOOR.vgtest`, `.stderr.exp`, and `.stdout.exp`, and builds `x87trigOOR` as a check program.

## Risks
Floating-point formatting and exact x87 stack behavior are sensitive. The struct offset assertions protect the inline assembly memory layout. Only the C2 status bit is retained, so other status changes are intentionally ignored.

## Test/Build Signals
Success is deterministic stdout showing result values and C2 status for each input. Boundary regressions appear as changed C2 values or unexpected stack outputs.
