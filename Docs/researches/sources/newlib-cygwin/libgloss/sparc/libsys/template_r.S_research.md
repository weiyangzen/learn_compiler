# Research: sources/newlib-cygwin/libgloss/sparc/libsys/template_r.S

## Purpose
This file is the source template for SPARC libsys syscall stubs that can emit either reentrant or non-reentrant forms.

## Important APIs/Data Structures
It defines `concat`, `concat3`, `makesys`, and `make_r_fn`, then conditionally invokes `defsyscall_r(_func_r, SYS_func)` under `REENT` or `defsyscall(func, SYS_func)` otherwise.

## Control Flow
`Makefile.in` preprocesses this file for each syscall and pipes the output through `sed` to turn leading placeholder underscores into preprocessor directives. The generated result is assembled as either normal or `_r.o` stubs.

## Dependencies
It includes `syscallasm.h` and depends on makefile-supplied `func`, the sed transformation, and syscall constants from `syscall.h`.

## Integration Points
It supplies close, fstat, getpid, kill, lseek, open, read, stat, unlink, and write wrappers for newlib, including reentrant variants when configured.

## Risks
The placeholder directive trick is brittle and easy to break with formatting changes. Reentrant wrappers depend on the argument-shifting convention in `syscallasm.h`.

## Test/Build Signals
Build signals are generated normal and `_r.o` files with correct symbol names. Runtime validation should exercise both normal and reentrant syscall error paths.
