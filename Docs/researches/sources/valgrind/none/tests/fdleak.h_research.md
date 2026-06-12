# Research: sources/valgrind/none/tests/fdleak.h

## Purpose
Shared helper header for fd-leak tests, providing includes and a checked syscall macro.

## Important APIs/Data Structures
The header defines shared types/macros for consumers. Includes are `stdlib.h`, `unistd.h`, `stdio.h`, `sys/stat.h`; macros include `_FDLEAK_H_`, `_GNU_SOURCE`, `DO`; declared or inline helper names include no standalone functions detected. The key API is `DO(op)`, a GNU statement-expression wrapper that executes a syscall-like operation, reports failures with `perror`, exits on error, and returns the successful result.

## Control Flow
There is no standalone runtime entry point. Control flow is introduced into including translation units through inline helpers and generated macros, so call order is owned by each test program that includes the header.

## Dependencies
Dependencies are the included headers (`stdlib.h`, `unistd.h`, `stdio.h`, `sys/stat.h`) plus compiler support for any macro extensions used by the harness.

## Integration Points
Integration points are source files in the same test directory that include the header to share checked syscall wrappers or SIMD test-generation machinery.

## Risks
Risks include macro side effects, compiler-extension dependence, duplicated typedefs, and accidental changes that affect many tests because this header is shared.

## Test/Build Signals
Build signals come from every dependent test compiling cleanly. Test signals are stable output from all programs using the header and absence of spurious fd-leak or SIMD result diffs.
