# Research: sources/newlib-cygwin/newlib/libc/machine/csky/setjmp.S

## Purpose
Implements C-SKY `setjmp` and `longjmp` for CK801, CK802, and larger C-SKY register sets.

## Important APIs/Data Structures
Exports `setjmp` and `longjmp`. The saved register set varies by architecture macro: CK801 stores `r4-r8`, `r15`, and `sp`; CK802 stores `r4-r11`, `r15`, `sp`; other variants also store `r16-r17` and `r26-r31`.

## Control Flow
`setjmp` stores the architecture-specific callee context into the buffer, returns zero, and `rts`. `longjmp` restores the same context, returns `val` in `r0`, converts zero to one, and returns to the restored link register.

## Dependencies
Depends on C-SKY assembly syntax, architecture macros `__CK801__`/`__CK802__`, and jmp buffer layouts matching each variant.

## Integration Points
Built as the C-SKY target implementation for libc nonlocal jumps.

## Risks
Risks include architecture-variant buffer-size mismatch and missing registers for a particular ABI. The zero-value conversion branch must occur after return register setup.

## Test/Build Signals
Assemble for CK801, CK802, and a full-register variant. Runtime tests should check zero/nonzero return values and callee-saved register restoration.
