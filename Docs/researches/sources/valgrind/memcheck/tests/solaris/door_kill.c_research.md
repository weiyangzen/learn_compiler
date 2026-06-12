# Research: sources/valgrind/memcheck/tests/solaris/door_kill.c

## Purpose
`sources/valgrind/memcheck/tests/solaris/door_kill.c` is a focused Valgrind Memcheck test artifact for Solaris door server LWP signal/kill tracking test. It belongs to the listed subset and should be understood as regression coverage rather than reusable application code.

## Important APIs/Data Structures
The important local interfaces and data structures are `server_lwpid`, `server_procedure`, custom server thread creation, and `signal_handler`. These names define the test surface that Memcheck, the compiler, or the platform ABI must preserve for the expected diagnostics to remain meaningful.

## Control Flow
The control flow creates a door server thread, records its LWP id, signals it, and verifies cleanup under Valgrind thread tracking. The file keeps the scenario compact so that a failure usually points at the relevant Memcheck wrapper, instruction semantic, signal path, or build rule.

## Dependencies
The file depends on Solaris or illumos system headers and syscalls named in the source, the Memcheck test build rules, and any feature gate or link library declared by the Solaris `Makefile.am`.

## Integration Points
The integration point is Memcheck's Solaris syscall, libc, loader, thread, or IPC wrapper coverage. The test verifies that Valgrind marks exactly the right scalar arguments and memory ranges as inputs or outputs.

## Risks
Risk comes from Solaris and illumos version drift, optional syscall availability, environmental services, and intentionally invalid or undefined arguments. Expected output is tightly coupled to wrapper semantics and filters.

## Test/Build Signals
Useful signals are successful Solaris-only compilation/linking under the feature gate, deterministic expected stdout or filtered stderr, and no assertion failure from the expected syscall or API result.
