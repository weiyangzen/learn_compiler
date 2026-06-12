# Research: sources/newlib-cygwin/libgloss/mt/kill.c

## Purpose
This mt libgloss file implements the Newlib-facing `kill` routine for send a signal by forwarding the call to the target monitor through `TRAP0` (`SYS_exit`).

## Important APIs/Data Structures
Important symbols: `kill`. Syscall references: `SYS_exit`. Data structures/macros: none visible in this file.

## Control Flow
`_kill` does not signal another process; it forwards `SYS_exit` with status `0xdead` through `TRAP0`.

## Dependencies
It includes `_ansi.h`, `sys/types.h`, `sys/stat.h`, `trap.h` and depends on local `trap.h` plus syscall numbers from `syscall.h` through that header.

## Integration Points
It is part of the mt libgloss syscall surface linked from the architecture library and satisfies Newlib low-level hooks or POSIX names expected by applications.

## Risks
Any attempted signal delivery terminates or traps the program instead of implementing POSIX signal semantics.

## Test/Build Signals
No standalone unit test is present in this file. Build validation should confirm that MT `Makefile.in` builds this into `libsim.a` or installs it as a CRT/startup object, and runtime validation should exercise the exported symbol under the matching simulator/monitor.
