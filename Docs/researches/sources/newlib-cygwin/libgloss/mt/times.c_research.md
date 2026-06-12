# Research: sources/newlib-cygwin/libgloss/mt/times.c

## Purpose
This mt libgloss file implements the Newlib-facing `times` routine for return process times by forwarding the call to the target monitor through `TRAP0` (`SYS_times`).

## Important APIs/Data Structures
Important symbols: `times`. Syscall references: `SYS_times`. Data structures/macros: `struct tms`.

## Control Flow
Callers enter `times`, arguments are passed unchanged into the `TRAP0` macro, and `trap.S`/`__trap0` performs the monitor syscall and propagates monitor error codes into `errno` where that trap layer supports it.

## Dependencies
It includes `_ansi.h`, `sys/types.h`, `sys/stat.h`, `trap.h`, `sys/times.h` and depends on local `trap.h` plus syscall numbers from `syscall.h` through that header.

## Integration Points
It is part of the mt libgloss syscall surface linked from the architecture library and satisfies Newlib low-level hooks or POSIX names expected by applications.

## Risks
The implementation assumes the simulator or monitor implements the requested syscall number and ABI. Argument-size mismatches are risky because pointers and integer values are passed directly through the trap interface.

## Test/Build Signals
No standalone unit test is present in this file. Build validation should confirm that MT `Makefile.in` builds this into `libsim.a` or installs it as a CRT/startup object, and runtime validation should exercise the exported symbol under the matching simulator/monitor.
