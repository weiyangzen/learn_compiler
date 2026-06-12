# Research: sources/newlib-cygwin/libgloss/sparc/libsys/template.S

## Purpose
This file is the source template for non-reentrant SPARC libsys syscall stubs.

## Important APIs/Data Structures
It defines preprocessor helpers `concat` and `makesys`, then invokes `defsyscall(func, SYS_func)` using the `func` macro supplied by the makefile.

## Control Flow
During `make`, the file is preprocessed once per syscall name. The resulting concrete `.S` contains a wrapper that traps to the configured syscall number and handles errors through `cerror`.

## Dependencies
It includes `syscallasm.h` for wrapper emission and syscall constants. It depends on `Makefile.in` defining `func` for each generated source.

## Integration Points
This template creates `chdir.S`, `lstat.S`, and non-reentrant forms of the template-driven syscall set in `libsys.a`.

## Risks
Any macro change affects every generated syscall. The template assumes each syscall name has a matching `SYS_<name>` constant.

## Test/Build Signals
Build signals are successful `stamp-srcs` generation and assembly of each concrete file. A missing syscall constant fails at preprocessing or assembly time.
