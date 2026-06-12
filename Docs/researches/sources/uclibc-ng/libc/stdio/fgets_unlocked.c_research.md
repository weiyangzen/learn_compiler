# Research: sources/uclibc-ng/libc/stdio/fgets_unlocked.c

## Purpose
Selector file that builds `fgets_unlocked` from `fgets.c`. It is a compile-time reuse shim so the unlocked line-input implementation is emitted separately from the locked wrapper while both stay behaviorally identical.

## Important APIs/Data Structures
Defines `__DO_UNLOCKED` and includes `fgets.c`. The selected API is `fgets_unlocked(char *s, int n, FILE *stream)`, which fills a caller buffer using private stream buffer macros and `__fgetc_unlocked`.

## Control Flow
Runtime behavior is the unlocked `fgets_unlocked` loop in `fgets.c`: validate the stream, reject nonpositive sizes by returning NULL, read until capacity, newline, EOF, or error, and NUL-terminate only when at least one byte was read. This selector adds no locking around that flow.

## Dependencies
Depends on `fgets.c`, `_stdio.h`, `and __fgetc_unlocked` from the unlocked byte-input object. The build must compile this selector after the core unlocked getc implementation is available for linking.

## Integration Points
Provides the unlocked public symbol and no-thread alias support. Higher-level code can use it when external locking is already in force, while threaded `fgets` wrappers continue to call the same underlying routine under a stream lock.

## Risks
Build macro mistakes can duplicate or omit `fgets` symbols. Runtime risks are the normal unlocked API risks: concurrent buffer mutation, EOF/error changes, or ungetc interactions are not synchronized by this function.

## Test/Build Signals
Build should export `fgets_unlocked once. Runtime tests should cover newline retention`, `small buffers`, `n <= 0`, `EOF before and after partial data`, `error propagation`, `and comparison with locked fgets`.
