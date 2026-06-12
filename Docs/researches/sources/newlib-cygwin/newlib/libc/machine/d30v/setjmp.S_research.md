# Research: sources/newlib-cygwin/newlib/libc/machine/d30v/setjmp.S

## Purpose
Implements D30V `setjmp` and `longjmp`, saving a broad register and system state set.

## Important APIs/Data Structures
Exports `setjmp` and `longjmp`. The buffer stores even/odd register pairs `r26-r63`, accumulator `a1`, `psw`, repeat counters/start/end, and modulo start/end registers.

## Control Flow
`setjmp` stores the full nonvolatile context and returns zero. `longjmp` restores registers and system state, preserves selected current PSW bits while restoring repeat/mode bits, returns the requested value in `r2`, and maps zero to one.

## Dependencies
Depends on D30V paired load/store instructions, accumulator/system-register moves, and ABI argument registers (`r2` buffer, `r3` value).

## Integration Points
Built as the D30V libc nonlocal jump implementation.

## Risks
Risks are high because system-register restoration can perturb processor mode, repeat state, or interrupt-related bits. Buffer ordering and PSW masking must match the ABI exactly.

## Test/Build Signals
Assemble for D30V and test callee registers, accumulator preservation, repeat/modulo state where possible, and zero-to-one conversion.
