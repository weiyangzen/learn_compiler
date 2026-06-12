# Research: sources/musl/src/process/posix_spawnattr_sched.c

## Purpose
Implements one `posix_spawnattr_*` API for initializing, destroying, getting, or setting spawn attributes consumed by the core spawn engine. The source is 25 lines and belongs to the `process` portion of the requested subset.

## Important APIs/data structures
- `posix_spawnattr_getschedparam`: `int posix_spawnattr_getschedparam(const posix_spawnattr_t *restrict attr, struct sched_param *restrict schedparam)`.
- `posix_spawnattr_setschedparam`: `int posix_spawnattr_setschedparam(posix_spawnattr_t *restrict attr, const struct sched_param *restrict schedparam)`.
- `posix_spawnattr_getschedpolicy`: `int posix_spawnattr_getschedpolicy(const posix_spawnattr_t *restrict attr, int *restrict policy)`.
- `posix_spawnattr_setschedpolicy`: `int posix_spawnattr_setschedpolicy(posix_spawnattr_t *attr, int policy)`.
- Data structures declared or shaped here: `sched_param`.

## Control flow
- Control flow includes about 0 visible branch/loop constructs, 4 returns, and 0 `goto` edges, so error exits and cleanup paths are part of the core behavior.

## Dependencies
- Included headers: `<spawn.h>`, `<sched.h>`, `<errno.h>`.

## Integration points
- Integrates with libc process-control APIs and the kernel process/syscall ABI; shell, spawn, and test harness code rely on these wrappers for child creation and status collection.

## Risks
- Process code is sensitive to async-signal-safety, cancellation state, file-descriptor inheritance, signal masks, and architecture-specific syscall ABI details.
- Error mapping is ABI-visible; incorrect `errno`, `h_errno`, `EAI_*`, `REG_*`, or status propagation will surface in conformance tests.
- Fork/spawn/exec paths must avoid unsafe operations in child contexts and must preserve close-on-exec, signal-mask, and file-action ordering semantics.

## Test/build signals
- Build signal: compiling `sources/musl/src/process/posix_spawnattr_sched.c` with its included headers exercises whether extracted prototypes, macros, and conditional syscall paths remain consistent.
- Runtime signal: process tests should verify success, failing execs, signal masks/defaults, descriptor actions, wait statuses, and architecture-specific syscall availability where relevant.
