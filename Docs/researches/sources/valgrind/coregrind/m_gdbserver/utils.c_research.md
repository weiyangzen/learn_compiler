# Research: sources/valgrind/coregrind/m_gdbserver/utils.c

## Purpose
`utils.c` provides small error and diagnostic routines adapted from GDB server code to Valgrind's messaging and control-flow mechanisms. It centralizes recoverable command errors, fatal process exits, warnings, and syscall-result error formatting.

## Important APIs/data structures
- `sr_perror(SysRes sr, const char *string, ...)` prints a Valgrind syscall error and a formatted message.
- `error(const char *string, ...)` prints a user message and long-jumps to the gdbserver top level.
- `fatal(const char *string, ...)` prints a user message and exits Valgrind with status 1.
- `warning(const char *string, ...)` prints a non-fatal user message.
- The code depends on `VG_MINIMAL_LONGJMP(toplevel)` declared in `server.h`.

## Control flow
Recoverable protocol or command errors call `error`, which uses `VG_(vmessage)` and returns control to the server command loop by long jump. Unrecoverable errors call `fatal`, which exits. `sr_perror` formats `SysRes` status before printing caller-provided context, while `warning` only emits a message and returns.

## Dependencies
The file includes `server.h`, which supplies Valgrind varargs messaging, `SysRes` helpers, `VG_(strerror)`, `VG_(exit)`, and the `toplevel` jump buffer.

## Integration points
`signals.c` calls `error` and `warning` for invalid signal input and conversion failures. Remote protocol and utility code declared by `server.h` can use these functions as GDB-server-compatible substitutes for standard error routines.

## Risks
`error` is non-local control flow, so callers must not expect stack cleanup after it. `fatal` exits the whole Valgrind process, not just a debugger connection. `sr_perror` prints a fallback message when passed a non-error `SysRes`, which helps diagnose misuse but may mask incorrect caller assumptions.

## Test/build signals
Build validation is straightforward because the file is small, but runtime signals include invalid monitor command handling, malformed packet handling, numeric signal errors, and syscall wrapper failures producing user-visible messages without corrupting the gdbserver loop.
