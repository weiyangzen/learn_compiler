# Research: sources/newlib-cygwin/libgloss/rx/abort.S

## Purpose
RX simulator/runtime abort veneer that maps `_abort` to the target kill syscall.

## Important APIs/Data Structures
Exports `_abort` and uses `SYSCALL(SYS_kill)` from the RX syscall macro environment.

## Control Flow
When `_abort` is called, the assembly expands the syscall macro and enters the simulator/monitor syscall path for `SYS_kill`.

## Dependencies
Depends on the RX syscall macro header included by the surrounding build and on simulator support for the kill syscall.

## Integration Points
Built as part of RX libgloss support according to the RX make fragment.

## Risks
Abort semantics are only as strong as the simulator syscall; it may not produce hosted signal behavior.

## Test/Build Signals
Assembly of `abort.o` and a program calling `abort()` under the RX simulator validate the veneer.
