# Research: sources/newlib-cygwin/libgloss/moxie/sim-close.S

## Purpose
This Moxie simulator wrapper implements ``_close`` by issuing a simulator software interrupt.

## Important APIs/Data Structures
Important symbols: `_close`, `close`, `.Lend`. Macros/constants: none visible in this file. Weak symbols: `close`.

## Control Flow
The wrapper exposes the Newlib low-level symbol, enters the simulator with `SYS_close`, and returns the simulator result to the caller; several files also weak-alias the POSIX name to the underscored hook.

## Dependencies
It depends on `../syscall.h` for simulator syscall numbers and on the Moxie SWI calling convention.

## Integration Points
It is included in `libsim.a` and, for some operations, reused by `libqemu.a` according to the Moxie make fragment.

## Risks
The wrapper has no local fallback; execution requires a simulator that recognizes the SWI number and preserves the expected registers.

## Test/Build Signals
No standalone unit test is present in this file. Build validation should confirm that Moxie `Makefile.inc` places related objects in `libsim.a` or `libqemu.a`, and runtime validation should exercise the exported symbol under the matching simulator/monitor.
