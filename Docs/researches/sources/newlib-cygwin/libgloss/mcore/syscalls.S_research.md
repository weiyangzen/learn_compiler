# Research: sources/newlib-cygwin/libgloss/mcore/syscalls.S

## Purpose
MCore GNU simulator syscall veneer.

## Important APIs/Data Structures
`_sbrk`, `_exit`, `utime`, stubs for `_close`, `_lseek`, `_open`, `_read`, `_times`, `_unlink`, `_write`, `brkval`.

## Control Flow
`_sbrk` maintains an aligned break value in data; `_exit` emits simulator opcode `0x5000` then loops; other stubs load syscall number and execute `0x50FF`.

## Dependencies
Depends on MCore simulator trap encoding, `_end`, and MCore register conventions.

## Integration Points
Provides `libsim.a` syscall implementations selected by `Makefile.inc`.

## Risks
Assembly exports both underscored and non-underscored names via the macro; trap ABI drift breaks all hosted calls.

## Test/Build Signals
Build signal is `syscalls.o`; runtime signal is simulator-backed syscalls.
