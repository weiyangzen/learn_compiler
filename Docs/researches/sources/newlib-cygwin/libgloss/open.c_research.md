# Research: sources/newlib-cygwin/libgloss/open.c

## Purpose
Provides the generic top-level libgloss `open` stub for targets without filesystem support.

## Important APIs/Data Structures
Exports `int open(const char *buf, int flags, int mode)`. It includes `glue.h` and uses `errno`.

## Control Flow
The function ignores its arguments, sets `errno = EIO`, and returns `-1`.

## Dependencies
Depends on `<errno.h>` and local `glue.h`.

## Integration Points
Acts as a fallback syscall implementation for libgloss configurations that do not supply target-specific open support.

## Risks
Any application expecting filesystem access will fail uniformly with `EIO`; the stub does not distinguish unsupported operation from actual I/O failure.

## Test/Build Signals
Build signal is successful linkage of applications referencing `open`. Runtime signal is deterministic `-1/EIO` for any path and flags.
