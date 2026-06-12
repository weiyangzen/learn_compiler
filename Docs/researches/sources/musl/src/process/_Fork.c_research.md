# Research: sources/musl/src/process/_Fork.c

## Purpose
Implements `_Fork.c` as part of the musl process creation, exec, spawn, and wait surface, with behavior inferred from its listed source only. The source is 43 lines and belongs to the `process` portion of the requested subset.

## Important APIs/data structures
- `__post_Fork`: `void __post_Fork(int ret)`.
- `_Fork`: `pid_t _Fork(void)`.
- `__aio_atfork`: `weak alias for dummy`.
- Internal helpers: `dummy`.

## Control flow
- Control flow includes about 3 visible branch/loop constructs, 1 returns, and 0 `goto` edges, so error exits and cleanup paths are part of the core behavior.

## Dependencies
- Included headers: `<unistd.h>`, `<signal.h>`, `"syscall.h"`, `"libc.h"`, `"lock.h"`, `"pthread_impl.h"`, `"aio_impl.h"`, `"fork_impl.h"`.
- Observable helper/library calls: `__syscall`, `__restore_sigs`, `__aio_atfork`.
- Kernel syscalls referenced by name: `SYS_clone`, `SYS_fork`, `SYS_set_tid_address`.

## Integration points
- Integrates with libc process-control APIs and the kernel process/syscall ABI; shell, spawn, and test harness code rely on these wrappers for child creation and status collection.

## Risks
- Process code is sensitive to async-signal-safety, cancellation state, file-descriptor inheritance, signal masks, and architecture-specific syscall ABI details.
- Syscall ABI changes, time64 fallbacks, or architecture register conventions can silently break compatibility if prototypes and argument widening are changed.
- Fork/spawn/exec paths must avoid unsafe operations in child contexts and must preserve close-on-exec, signal-mask, and file-action ordering semantics.

## Test/build signals
- Build signal: compiling `sources/musl/src/process/_Fork.c` with its included headers exercises whether extracted prototypes, macros, and conditional syscall paths remain consistent.
- Runtime signal: process tests should verify success, failing execs, signal masks/defaults, descriptor actions, wait statuses, and architecture-specific syscall availability where relevant.
- Linkage signal: weak aliases in this file should be checked with symbol-table inspection as well as functional calls through both names.
