# Research: sources/uclibc-ng/libc/sysdeps/linux/xtensa/__longjmp.S

## Purpose

Restores an Xtensa `jmp_buf` and transfers control back to the saved `setjmp` continuation.

## Important APIs/Data Structures

Exports `__longjmp` and hidden definition metadata. It uses the Xtensa register window machinery, the `__window_spill` helper, and jmp buffer slots for saved stack pointer, return address, callee-saved registers, and optional signal-mask related state produced by `setjmp.S`.

## Control Flow

For windowed ABI it spills/invalidate windows, reconstructs the saved caller window and return address, sets the longjmp return value to at least one, and returns through an underflow-driven restoration path. For call0 ABI it directly restores saved registers and jumps to the saved PC.

## Dependencies

Depends on `sysdep.h`, Xtensa ABI definitions, `__window_spill`, and the exact `jmp_buf` layout from `bits/setjmp.h`/`jmpbuf-offsets.h`.

## Integration Points

Integrates with `_setjmp`, `setjmp`, `__sigsetjmp`, exception unwinding checks, and any libc/user code that uses non-local jumps.

## Risks

The core risk is ABI layout drift: a mismatched jmp buffer offset or window spill convention can restore the wrong stack/register state. Alloca between setjmp and longjmp is explicitly delicate on windowed Xtensa.

## Test/Build Signals

Signals are Xtensa assembly success for both call0/windowed ABI configurations and runtime tests for `setjmp`/`longjmp`, nested calls, and zero-valued longjmp arguments returning as one.
