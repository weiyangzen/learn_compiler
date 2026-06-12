# Research: sources/uclibc-ng/libc/stdio/feof_unlocked.c

## Purpose
Selector file that builds `feof_unlocked` from `feof.c`. It exists so the build can compile the unlocked EOF-query symbol as a separate object while reusing the shared implementation body and keeping locked/no-thread alias behavior centralized in one source.

## Important APIs/Data Structures
Defines `__DO_UNLOCKED` before including `feof.c`. The selected API is `feof_unlocked(FILE *stream)`, which reads the private EOF flag through `__FEOF_UNLOCKED(stream)` after `_stdio.h` validation.

## Control Flow
Compile-time inclusion selects the unlocked branch in `feof.c`; this file has no independent runtime branches. At runtime the emitted function validates the stream and returns the EOF flag without taking a stream lock, with no-thread builds also able to alias the locked `feof` name to the same implementation.

## Dependencies
Depends on `feof.c and`, `through it`, `_stdio.h for FILE` internals, stream validation, and the EOF flag macro. It also depends on the stdio Makefile compiling this selector separately from the locked branch.

## Integration Points
Part of the unlocked API build split used by uClibc stdio. It provides the public unlocked EOF query used by callers that already hold a lock or deliberately operate without internal locking.

## Risks
Macro misuse can generate the wrong symbol set or duplicate aliases. Runtime risk is that callers must provide their own synchronization when using the unlocked symbol, so concurrent reads or `clearerr` calls can change the observed EOF state.

## Test/Build Signals
Build should export `feof_unlocked` exactly once and should not duplicate `feof` in threaded builds. Runtime tests should read a stream to EOF, query `feof_unlocked`, call `clearerr`, and compare with locked `feof` where both are available.
