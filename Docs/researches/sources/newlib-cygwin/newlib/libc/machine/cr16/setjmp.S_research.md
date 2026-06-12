# Research: sources/newlib-cygwin/newlib/libc/machine/cr16/setjmp.S

## Purpose
Implements CR16 `_setjmp` and `_longjmp`, saving and restoring the architecture-defined nonvolatile context.

## Important APIs/Data Structures
Exports `_setjmp` and `_longjmp`. The jump buffer stores `r7-r11`, double registers `r12/r13`, return address `ra`, stack pointer `sp`, and return values in 16-bit or 32-bit form depending on `__INT32__`.

## Control Flow
`_setjmp` stores registers sequentially into the buffer and returns zero. `_longjmp` restores the same registers, loads `ra` and `sp`, moves the requested value into the return register, converts zero to one, and jumps to `ra`.

## Dependencies
Depends on CR16 assembly syntax, register-pair addressing, the `__INT32__` ABI switch, and a jmp buffer size/layout matching the stored sequence.

## Integration Points
Included by CR16 libc builds as the target nonlocal jump implementation. It must match `<setjmp.h>` for CR16.

## Risks
Risks include ABI-dependent return-register handling, fixed offset ordering, and restoring SP/RA in the wrong order. The comments mention r7-ra, sp, and pc, but the actual saved sequence must remain authoritative.

## Test/Build Signals
Assemble under both 16-bit-int and `__INT32__` configurations if supported. Runtime tests should verify zero-to-one conversion, callee register restoration, and nested jump buffers.
