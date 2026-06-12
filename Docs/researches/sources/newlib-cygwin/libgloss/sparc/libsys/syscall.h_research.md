# Research: sources/newlib-cygwin/libgloss/sparc/libsys/syscall.h

## Purpose
This header defines the minimal SPARC syscall number set needed by newlib for SunOS4 and Solaris2/SVR4-like environments.

## Important APIs/Data Structures
It exports `SYS_exit`, `SYS_getpid`, `SYS_kill`, file syscall constants, `SYS_brk`, directory/stat constants, and SVR4-specific values for `stat`, `fstat`, and `lstat`.

## Control Flow
There is no runtime control flow. Preprocessor conditionals select different stat-family syscall numbers when `SVR4` is defined.

## Dependencies
It is safe for assembler inclusion and is included by `syscallasm.h` and C code that needs syscall numbers.

## Integration Points
Generated syscall wrappers and hand-written assembly stubs use these constants as the ABI bridge to the host kernel or monitor.

## Risks
Wrong `SVR4` configuration maps stat calls to the wrong syscall numbers. The set is intentionally minimal and does not cover every POSIX call.

## Test/Build Signals
Build signals are successful preprocessing from both C and assembly files. Runtime checks should confirm each generated wrapper reaches the expected host syscall.
