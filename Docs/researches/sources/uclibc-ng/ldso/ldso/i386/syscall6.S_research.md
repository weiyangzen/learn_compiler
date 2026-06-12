# Research: sources/uclibc-ng/ldso/ldso/i386/syscall6.S

## Purpose
Includes the libc i386 six-argument syscall assembly implementation for dynamic-loader use.

## Important APIs/Data Structures
No local symbols are defined here; it includes `<libc/sysdeps/linux/i386/syscall6.S>`.

## Control Flow
Runtime control flow is supplied by the included libc assembly file, not by this wrapper.

## Dependencies
Depends on the libc sysdeps include path and i386 Linux syscall ABI.

## Integration Points
Provides the dynamic loader with six-argument syscall support, most notably for mmap-style calls when the generic syscall layer requires it.

## Risks
The wrapper inherits any assumptions from the libc implementation. Include-path drift would break the loader build.

## Test/Build Signals
Build success confirms the include path and assembly are available. Runtime validation includes loader syscalls requiring six arguments.
