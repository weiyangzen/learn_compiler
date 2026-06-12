# Research: sources/newlib-cygwin/newlib/libc/machine/pru/setjmp.s

## Purpose
Implements PRU `setjmp` and `longjmp` in assembly.

## Important APIs/Data Structures
Exports global `setjmp` and `longjmp`. The jump buffer stores `r2` through `r13` via block store/load using `r14` as the buffer pointer; `r15` carries the longjmp value.

## Control Flow
`setjmp` stores the saved register range into the buffer, loads zero into `r14`, and returns. `longjmp` restores the same register range, copies the requested return value to `r14`, substitutes 1 when that value is zero, and returns through the restored return state.

## Dependencies
Depends only on PRU assembler syntax and ABI register conventions visible in the comments/instructions.

## Integration Points
Provides libc nonlocal-jump support for PRU and is selected by the PRU `Makefile.inc`.

## Risks
Risks include an incorrect saved-register set, buffer-size mismatch with `jmp_buf`, and violating the C rule that `longjmp(..., 0)` makes `setjmp` return 1.

## Test/Build Signals
Build signal is PRU assembly success. Runtime tests should preserve callee-saved registers, stack/return address, and both zero and nonzero longjmp return values.
