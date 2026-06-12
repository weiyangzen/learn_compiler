# Research: sources/valgrind/gdbserver_tests/self_invalidate.c

## Purpose
Architecture-specific tiny fixture reproducing self-invalidation or translation-cache edge cases in gdbserver tests.

## Important APIs/Data Structures
For `VGA_amd64`, inline assembly manipulates `%eax`, `%ebx`, and `%rdi`, loops through arithmetic, then performs a raw syscall exit. For `VGA_mips32`/`VGA_mips64`, inline assembly performs an arithmetic branch loop.

## Control Flow
On amd64, the loop starts at 30, subtracts values and decrements until zero, then exits via platform-specific syscall number. On MIPS, the loop decrements by adding negative constants and branches until zero. Other architectures simply return zero.

## Dependencies
Depends on compiler-defined Valgrind architecture macros, inline assembly syntax, and raw syscall conventions for amd64 exit behavior.

## Integration Points
Used by `nlself_invalidate` gdbserver tests where debugger/Valgrind translation invalidation behavior matters.

## Risks
Comments note small assembly changes can stop reproducing the bug. The FreeBSD/Solaris amd64 syscall note relies on accidental harmless behavior for non-Linux cases.

## Test/Build Signals
Passing behavior is clean termination without Valgrind assertion or debugger hang.
