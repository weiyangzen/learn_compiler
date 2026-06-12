# Research: sources/valgrind/memcheck/tests/solaris/scalar_obsolete.c

## Purpose
`sources/valgrind/memcheck/tests/solaris/scalar_obsolete.c` is a focused Valgrind Memcheck test artifact for Solaris scalar syscall test for illumos-only obsolete syscall wrappers. It belongs to the listed subset and should be understood as regression coverage rather than reusable application code.

## Important APIs/Data Structures
The important local interfaces and data structures are common `scalar.h` macros, undefined `x0`, syscall result `res`, and probes for old open, link, unlink, chmod, chown, stat, access, mkdir, symlink, readlink, and rename style calls. These names define the test surface that Memcheck, the compiler, or the platform ABI must preserve for the expected diagnostics to remain meaningful.

## Control Flow
The control flow allocates an uninitialised long into `x0`, runs the syscall probe or noinline helpers, and asserts expected failure or success. The file keeps the scenario compact so that a failure usually points at the relevant Memcheck wrapper, instruction semantic, signal path, or build rule.

## Dependencies
The file depends on Solaris or illumos system headers and syscalls named in the source, the Memcheck test build rules, and any feature gate or link library declared by the Solaris `Makefile.am`.

## Integration Points
The integration point is Memcheck's Solaris syscall, libc, loader, thread, or IPC wrapper coverage. The test verifies that Valgrind marks exactly the right scalar arguments and memory ranges as inputs or outputs.

## Risks
Risk comes from Solaris and illumos version drift, optional syscall availability, environmental services, and intentionally invalid or undefined arguments. Expected output is tightly coupled to wrapper semantics and filters.

## Test/Build Signals
Useful signals are successful Solaris-only compilation/linking under the feature gate, deterministic expected stdout or filtered stderr, and no assertion failure from the expected syscall or API result.
