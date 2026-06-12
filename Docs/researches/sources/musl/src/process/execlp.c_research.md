# Research: sources/musl/src/process/execlp.c

## Purpose
Implements one of the `exec*` family wrappers, adapting varargs/path-search/environment conventions to the underlying `execve` interface. The source is 22 lines and belongs to the `process` portion of the requested subset.

## Important APIs/data structures
- `execlp`: `int execlp(const char *file, const char *argv0, ...)`.

## Control flow
- Control flow is intentionally small: validate/adapt arguments if needed, call the underlying helper or syscall, and return the result directly.

## Dependencies
- Included headers: `<unistd.h>`, `<stdarg.h>`.
- Observable helper/library calls: `execvp`.

## Integration points
- Calls other symbols in this listed subset such as `execvp` from `sources/musl/src/process/execvp.c`.
- Integrates with libc process-control APIs and the kernel process/syscall ABI; shell, spawn, and test harness code rely on these wrappers for child creation and status collection.

## Risks
- Process code is sensitive to async-signal-safety, cancellation state, file-descriptor inheritance, signal masks, and architecture-specific syscall ABI details.
- Fork/spawn/exec paths must avoid unsafe operations in child contexts and must preserve close-on-exec, signal-mask, and file-action ordering semantics.

## Test/build signals
- Build signal: compiling `sources/musl/src/process/execlp.c` with its included headers exercises whether extracted prototypes, macros, and conditional syscall paths remain consistent.
- Runtime signal: process tests should verify success, failing execs, signal masks/defaults, descriptor actions, wait statuses, and architecture-specific syscall availability where relevant.
