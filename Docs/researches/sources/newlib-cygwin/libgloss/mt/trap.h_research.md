# Research: sources/newlib-cygwin/libgloss/mt/trap.h

## Purpose
This mt header declares `__trap0` and maps the convenience `TRAP0(f,p1,p2,p3)` macro onto that low-level trap function.

## Important APIs/Data Structures
Macros/constants: `TRAP0`. Declared data/functions: none visible in this file.

## Control Flow
C syscall wrappers include this header, expand `TRAP0`, and link against the architecture `trap.S` implementation.

## Dependencies
It includes `syscall.h` for `SYS_*` numbers and depends on a matching `__trap0` implementation.

## Integration Points
It is the common interface between C wrappers and the assembly monitor trap bridge.

## Risks
Any prototype or argument-order mismatch affects every syscall wrapper using `TRAP0`.

## Test/Build Signals
No standalone unit test is present in this file. Build validation should confirm that MT `Makefile.in` builds this into `libsim.a` or installs it as a CRT/startup object, and runtime validation should exercise the exported symbol under the matching simulator/monitor.
