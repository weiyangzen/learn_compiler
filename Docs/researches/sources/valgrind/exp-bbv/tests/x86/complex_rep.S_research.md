# Research: sources/valgrind/exp-bbv/tests/x86/complex_rep.S

## Purpose
x86 assembly stress test for exp-bbv handling of tricky `rep stosb` cases, including back-to-back repeats, zero-count repeats, and repeats inside loops.

## Important APIs/Data Structures
Exports `_start`, uses `%ecx` repeat counts, `%edi` destination pointer, `%eax` byte source, and a 16 KiB `buffer1` local common allocation.

## Control Flow
The program clears the direction flag, stores one repeated byte sequence, immediately executes additional zero-count repeats, tests an explicitly zeroed `%ecx`, then loops 1024 times executing two 1024-byte `rep stosb` operations per iteration before exiting through the OS-specific syscall path.

## Dependencies
Depends on x86 string instruction semantics, assembler preprocessing for `VGO_darwin`, `VGO_freebsd`, `VGO_linux`, or `VGO_solaris`, and freestanding linkage.

## Integration Points
Built by the x86 exp-bbv makefile and checked by `complex_rep.vgtest` against expected stderr.

## Risks
The point of the test is corner-case instrumentation, so even reasonable-looking normalization of repeated string operations can break expected BBV counts. OS-specific exit code must match the configured platform.

## Test/Build Signals
Expected behavior is silent successful exit and an exp-bbv instruction count close to the documented hardware-counter-derived total.
