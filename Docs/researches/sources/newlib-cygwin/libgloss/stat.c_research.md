# Research: sources/newlib-cygwin/libgloss/stat.c

## Purpose
Generic libgloss fallback `stat` implementation for targets with no filesystem support; it sets `errno` to `EIO` and fails.

## Important APIs/Data Structures
- Functions: `stat`.
- Local/declared structs include `stat`.

## Control Flow
`stat` ignores filesystem lookup, sets `errno = EIO`, and returns `-1` to signal unsupported filesystem status.

## Dependencies
- Includes: `sys/stat.h`, `errno.h`, `glue.h`.

## Integration Points
- Integrated as a generic libgloss fallback symbol for targets that do not provide their own implementation.

## Risks
- Generic fallback behavior may be unsuitable for targets that expect real filesystem/syscall support.
- The file has no local unit-test harness in the source itself; validation is through target build/link and runtime smoke tests.

## Test/Build Signals
- Build signal: generic libgloss fallback compiles with `<sys/stat.h>`, `<errno.h>`, and `glue.h`; runtime signal is consistent `EIO` failure.
