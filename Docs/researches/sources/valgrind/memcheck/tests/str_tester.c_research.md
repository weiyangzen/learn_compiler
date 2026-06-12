# Research: sources/valgrind/memcheck/tests/str_tester.c

## Purpose

`str_tester.c` is a standalone libc string and memory routine regression harness imported from GNU libc and adapted for Valgrind's Memcheck tests. It validates expected semantics for common string, byte, and BSD compatibility functions while also stressing alignment-sensitive implementations that might read past a string terminator or mishandle signed characters.

## Important APIs/Data Structures

- `check(int thing, int number)` records a failed numbered subtest against the current routine name in global `it`.
- `equal(const char *a, const char *b, int number)` wraps `strcmp` equality checks for expected string results.
- Global buffers `one[50]`, `two[50]`, and `cp` are reused across test functions as destination, source, and tokenizer state.
- `SIMPLE_COPY(fn, n, str, ntest)` expands copy-function checks for `strcpy`/`stpcpy` style routines.
- Test functions cover `strcmp`, `strcpy`, `stpcpy`, optional `stpncpy`, `strcat`, `strncat`, `strncmp`, `strncpy`, `strlen`, `strchr`, optional `strchrnul`, optional `rawmemchr`, `index`, `strrchr`, optional `memrchr`, `rindex`, `strpbrk`, `strstr`, `strspn`, `strcspn`, `strtok`, `strtok_r`, `strsep`, `memcmp`, `memchr`, `memcpy`, optional `mempcpy`, `memmove`, `memccpy`, `memset`, `bcopy`, `bzero`, `bcmp`, optional `strndup`, `strerror`, `strcasecmp`, `strncasecmp`, and `strcasestr`.

## Control Flow

`main()` runs the tests in dependency order: `strcmp` first because `equal()` uses it, then copy routines used by later setup, followed by comparison, search, tokenization, memory, BSD, allocation, error-string, and case-insensitive routines. Each test sets `it`, performs a series of numbered checks, and increments the shared `errors` count on failure. Several routines allocate stack buffers and deliberately vary pointer offsets so optimized libc implementations are exercised at many alignments and near embedded terminators. The process exits successfully only if no check failed; otherwise it prints the total failure count and exits with failure.

## Dependencies

The file uses standard C/POSIX headers for errno, I/O, allocation, string APIs, BSD string APIs, and file constants. It includes `../../config.h` for feature macros such as `HAVE_STPNCPY`, `HAVE_STRCHRNUL`, `HAVE_RAWMEMCHR`, `HAVE_MEMRCHR`, `HAVE_MEMPCPY`, `HAVE_STRNDUP`, and linker compatibility. `_GNU_SOURCE` is enabled, and inline string functions are suppressed unless `DO_STRING_INLINES` is defined.

## Integration Points

The harness integrates with Valgrind's memcheck test suite as an executable whose stdout/stderr and exit code expose libc behavior under instrumentation. Feature macros select platform-specific subtests so the same source can build on libc variants with different GNU/BSD extensions. The alignment loops are particularly relevant to Memcheck because they can reveal implementations that use wide loads beyond valid string ranges.

## Risks

The test intentionally leans on non-ISO extensions (`strsep`, `strdupa`, `rawmemchr`, BSD aliases) and therefore needs config guards. Some checks assume C locale behavior for case-insensitive comparisons. Optimized libc routines may legally use implementation techniques that are hard for memory tools to model, so changing alignment buffers or terminator placement can alter whether Memcheck reports overreads. The `CHECK` mechanism only records failures; it does not abort immediately, so later failures can cascade if early setup functions are broken.

## Test/Build Signals

Successful execution returns `EXIT_SUCCESS` and prints no failure summary. Failure output has the form `<routine> flunked test <number>` and then `<n> errors.`. Build coverage depends on config detection for optional libc functions and platform guards around `strdupa`. Under Memcheck, absence of unexpected invalid reads/writes during alignment-heavy string searches and copies is an important signal in addition to the process exit status.
