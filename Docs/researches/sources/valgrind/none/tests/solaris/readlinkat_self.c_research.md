# Research: sources/valgrind/none/tests/solaris/readlinkat_self.c

## Purpose
Checks Solaris handling of `readlinkat` for `/proc/self/path/a.out`, including ignored directory fd behavior, truncation, and bad output pointers.

## Important APIs/Data Structures
`readlinkat`, `realpath`, `assert`, `errno`, `EFAULT`, `PATH_MAX`, and buffer sentinel checks are central.

## Control Flow
The program reads the executable path with a bogus dirfd, compares it with `realpath(argv[0])`, repeats into a 10-byte buffer to verify no terminator overwrite, then calls `readlinkat` with address `1` and expects `EFAULT`.

## Dependencies
Depends on Solaris procfs executable path emulation and `../../config.h`.

## Integration Points
Targets Valgrind syscall wrapper correctness for `readlinkat` special procfs paths and faulting user buffers.

## Risks
The `realpath` return value is unchecked, so a resolution failure would leave an undefined comparison target. The exact path equality assumes the test executable path resolves the same way as procfs.

## Test/Build Signals
Passes via assertions only. Optional argv output prints return and buffer for debugging.
