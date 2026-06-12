# Research: sources/valgrind/none/tests/amd64-solaris/coredump_single_thread.c

## Purpose
Produces a controlled single-thread core dump so Solaris `mdb` can verify Valgrind core-dump support for general-purpose registers and stack trace reconstruction.

## Important APIs/Data Structures
Uses inline AMD64 assembly in `inner` to set known values in `%rax`, `%rbx`, `%rcx`, `%rdx`, `%rsi`, `%rdi`, `%r8` through `%r15`, and `%rsp`, then writes through an invalid address. Functions are marked `noinline` to preserve stack shape.

## Control Flow
`main` calls `outer`, which calls `inner`. `inner` seeds registers, changes `%rsp`, faults by writing to address derived from `%rax`, and includes `ud2` as an unreachable guard.

## Dependencies
Depends on Solaris AMD64 signal/core behavior, GCC inline assembly, `mdb` post-test scripts, and Valgrind's synthetic core writer.

## Integration Points
Built by `amd64-solaris/Makefile.am` and analyzed by `coredump_single_thread_mdb` after the run. Complements the SSE core-dump test.

## Risks
The source lists `%rsp` as a clobber, which can be compiler-sensitive. Stack reconstruction depends on not corrupting `%rbp`. Core filenames and `mdb` formatting require filtering.

## Test/Build Signals
The program is expected to crash and produce `vgcore.*`; success is determined by the post-check output matching expected status, register, and stack trace data.
