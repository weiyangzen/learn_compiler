# Research: sources/newlib-cygwin/libgloss/rx/rxsys.h

## Purpose
This header is the RX assembly syscall wrapper generator. It hides the repeated interrupt-255 calling sequence used by the small RX libgloss syscall files.

## Important APIs/Data Structures
It defines `SYS__exit` as an alias for `SYS_exit`, `syscall_body number`, `do_syscall name number`, `S(name)`, and `SYSCALL(number)`. `do_syscall` emits `__name`, a weak `_name`, and the common body.

## Control Flow
Preprocessing maps each wrapper's requested name to a `SYS_*` constant. The generated body moves the syscall number into `r5`, executes `int #255`, and returns. `SYSCALL(number)` exposes only the trap body for custom files such as `exit.S`.

## Dependencies
It includes `syscall.h` for syscall numbers and depends on RX assembler syntax for `.macro`, `.global`, `.weak`, `mov`, `int`, and `rts`.

## Integration Points
All RX assembly syscall veneers in this work item include this header, so changes here alter the ABI surface of many libgloss routines at once.

## Risks
The header assumes interrupt 255 is reserved for system calls and that `r5` is the monitor's syscall-number register. It deliberately does not handle errno, reentrancy, or argument shuffling.

## Test/Build Signals
Build signals are assembly success for every including file and correct expansion of weak/public labels. Runtime validation should confirm the monitor sees the expected call numbers.
