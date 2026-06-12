# Research: sources/newlib-cygwin/libgloss/mn10300/_exit.c

## Purpose
This mn10300 termination hook runs static destructors from `__dtors` to `__dtors_end` and then exits through the monitor syscall.

## Important APIs/Data Structures
Important symbols: `_do_dtors`, `_exit`. Syscall references: `SYS_exit`. Data structures/macros: none visible in this file.

## Control Flow
`_exit` calls a private destructor loop and then invokes `TRAP0(SYS_exit, status, 0, 0)`; the destructor pointer is static so recursive exit calls continue from the next destructor.

## Dependencies
It depends on linker-provided destructor-array symbols, `_ansi.h`, `sys/types.h`, `sys/stat.h`, `trap.h`, and the local trap interface.

## Integration Points
It is part of the mn10300 libgloss syscall surface linked from the architecture library and satisfies Newlib low-level hooks or POSIX names expected by applications.

## Risks
Destructors run late, after higher-level shutdown may already have started; if the monitor does not halt on `SYS_exit`, control can continue unexpectedly because this function has no local infinite loop.

## Test/Build Signals
No standalone unit test is present in this file. Build validation should confirm that architecture `Makefile.inc` lists the companion CRT/syscall objects for the eval/sim libraries, and runtime validation should exercise the exported symbol under the matching simulator/monitor.
