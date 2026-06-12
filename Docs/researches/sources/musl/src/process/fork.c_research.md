# Research: sources/musl/src/process/fork.c

## Purpose
Implements libc `fork` with musl atfork handlers, signal blocking, thread-list coordination, and syscall handoff. The source is 90 lines and belongs to the `process` portion of the requested subset.

## Important APIs/data structures
- `fork`: `pid_t fork(void)`.
- `__at_quick_exit_lockptr`: `weak alias for dummy_lockptr`.
- `__atexit_lockptr`: `weak alias for dummy_lockptr`.
- `__gettext_lockptr`: `weak alias for dummy_lockptr`.
- `__locale_lockptr`: `weak alias for dummy_lockptr`.
- `__random_lockptr`: `weak alias for dummy_lockptr`.
- `__sem_open_lockptr`: `weak alias for dummy_lockptr`.
- `__stdio_ofl_lockptr`: `weak alias for dummy_lockptr`.
- `__syslog_lockptr`: `weak alias for dummy_lockptr`.
- `__timezone_lockptr`: `weak alias for dummy_lockptr`.
- `__bump_lockptr`: `weak alias for dummy_lockptr`.
- `__vmlock_lockptr`: `weak alias for dummy_lockptr`.
- Internal helpers: `dummy`, `dummy_0`.

## Control flow
- Control flow includes about 12 visible branch/loop constructs, 1 returns, and 0 `goto` edges, so error exits and cleanup paths are part of the core behavior.

## Dependencies
- Included headers: `<unistd.h>`, `<errno.h>`, `"libc.h"`, `"lock.h"`, `"pthread_impl.h"`, `"fork_impl.h"`.
- Observable helper/library calls: `__block_app_sigs`, `__restore_sigs`, `__fork_handler`, `__malloc_atfork`, `__aio_atfork`, `__inhibit_ptc`, `__release_ptc`, `fork`.

## Integration points
- Calls other symbols in this listed subset such as `_Fork` from `sources/musl/src/process/_Fork.c`.
- Integrates with libc process-control APIs and the kernel process/syscall ABI; shell, spawn, and test harness code rely on these wrappers for child creation and status collection.

## Risks
- Process code is sensitive to async-signal-safety, cancellation state, file-descriptor inheritance, signal masks, and architecture-specific syscall ABI details.
- Error mapping is ABI-visible; incorrect `errno`, `h_errno`, `EAI_*`, `REG_*`, or status propagation will surface in conformance tests.
- Fork/spawn/exec paths must avoid unsafe operations in child contexts and must preserve close-on-exec, signal-mask, and file-action ordering semantics.

## Test/build signals
- Build signal: compiling `sources/musl/src/process/fork.c` with its included headers exercises whether extracted prototypes, macros, and conditional syscall paths remain consistent.
- Runtime signal: process tests should verify success, failing execs, signal masks/defaults, descriptor actions, wait statuses, and architecture-specific syscall availability where relevant.
- Linkage signal: weak aliases in this file should be checked with symbol-table inspection as well as functional calls through both names.
