# Research: sources/uclibc-ng/libc/stdio/ferror_unlocked.c

## Purpose
Selector file that builds `ferror_unlocked` from `ferror.c`. It lets the build emit the unlocked error-status API as its own object while keeping the actual flag-query logic shared with the locked implementation.

## Important APIs/Data Structures
Defines `__DO_UNLOCKED` and includes `ferror.c`. The selected API is `ferror_unlocked(FILE *stream)`, which validates the private `FILE` object and returns `__FERROR_UNLOCKED(stream)`.

## Control Flow
All runtime behavior comes from the unlocked branch in `ferror.c`. The emitted function performs stream validation, reads the error flag, and returns it directly without automatic locking; no-thread builds can alias `ferror` to the same body.

## Dependencies
Depends on `ferror.c and`, `through it`, `_stdio.h for FILE layout`, `validation`, `and error-flag access. Correct symbol selection also depends on the Makefile compiling this selector with __DO_UNLOCKED` isolated to this translation unit.

## Integration Points
Build split for the unlocked stdio status API. It observes errors set by `_READ.c`, `_WRITE.c`, transition helpers, and higher-level input/output routines.

## Risks
Missing or duplicate symbols are the main build risk. At runtime, unlocked access can race with concurrent I/O or `clearerr`, so callers must coordinate if they need a stable error-state observation.

## Test/Build Signals
Build should export `ferror_unlocked` once and keep locked `ferror` separate in threaded builds. Runtime tests should force read/write errors, query both locked and unlocked forms, and verify `clearerr` clears the reported state.
