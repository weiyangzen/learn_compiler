# Research: sources/musl/src/process/waitid.c

## Purpose
Implements one of the process wait APIs by adapting POSIX wait semantics to musl syscall wrappers and status/result conventions. The source is 7 lines and belongs to the `process` portion of the requested subset.

## Important APIs/data structures
- `waitid`: `int waitid(idtype_t type, id_t id, siginfo_t *info, int options)`.

## Control flow
- Control flow is intentionally small: validate/adapt arguments if needed, call the underlying helper or syscall, and return the result directly.

## Dependencies
- Included headers: `<sys/wait.h>`, `"syscall.h"`.
- Observable helper/library calls: `waitid`.
- Kernel syscalls referenced by name: `SYS_waitid`.

## Integration points
- Integrates with libc process-control APIs and the kernel process/syscall ABI; shell, spawn, and test harness code rely on these wrappers for child creation and status collection.

## Risks
- Process code is sensitive to async-signal-safety, cancellation state, file-descriptor inheritance, signal masks, and architecture-specific syscall ABI details.
- Syscall ABI changes, time64 fallbacks, or architecture register conventions can silently break compatibility if prototypes and argument widening are changed.
- Fork/spawn/exec paths must avoid unsafe operations in child contexts and must preserve close-on-exec, signal-mask, and file-action ordering semantics.

## Test/build signals
- Build signal: compiling `sources/musl/src/process/waitid.c` with its included headers exercises whether extracted prototypes, macros, and conditional syscall paths remain consistent.
- Runtime signal: process tests should verify success, failing execs, signal masks/defaults, descriptor actions, wait statuses, and architecture-specific syscall availability where relevant.
