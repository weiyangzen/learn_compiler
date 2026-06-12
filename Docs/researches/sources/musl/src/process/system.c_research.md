# Research: sources/musl/src/process/system.c

## Purpose
Implements `system`, spawning the shell command with signal-mask handling and waiting for completion. The source is 46 lines and belongs to the `process` portion of the requested subset.

## Important APIs/data structures
- `system`: `int system(const char *cmd)`.
- Data structures declared or shaped here: `sigaction`.
- ABI/error constants referenced: `POSIX_SPAWN_SETSIGDEF`, `POSIX_SPAWN_SETSIGMASK`.

## Control flow
- Control flow includes about 6 visible branch/loop constructs, 2 returns, and 0 `goto` edges, so error exits and cleanup paths are part of the core behavior.

## Dependencies
- Included headers: `<unistd.h>`, `<stdlib.h>`, `<signal.h>`, `<sys/wait.h>`, `<spawn.h>`, `<errno.h>`, `"pthread_impl.h"`.
- Observable helper/library calls: `posix_spawn`, `waitpid`.

## Integration points
- Calls other symbols in this listed subset such as `posix_spawn` from `sources/musl/src/process/posix_spawn.c`, `posix_spawnattr_destroy` from `sources/musl/src/process/posix_spawnattr_destroy.c`, `posix_spawnattr_init` from `sources/musl/src/process/posix_spawnattr_init.c`, `posix_spawnattr_setflags` from `sources/musl/src/process/posix_spawnattr_setflags.c`, `posix_spawnattr_setsigdefault` from `sources/musl/src/process/posix_spawnattr_setsigdefault.c`, `posix_spawnattr_setsigmask` from `sources/musl/src/process/posix_spawnattr_setsigmask.c`, `waitpid` from `sources/musl/src/process/waitpid.c`.
- Integrates with libc process-control APIs and the kernel process/syscall ABI; shell, spawn, and test harness code rely on these wrappers for child creation and status collection.

## Risks
- Process code is sensitive to async-signal-safety, cancellation state, file-descriptor inheritance, signal masks, and architecture-specific syscall ABI details.
- Error mapping is ABI-visible; incorrect `errno`, `h_errno`, `EAI_*`, `REG_*`, or status propagation will surface in conformance tests.
- Fork/spawn/exec paths must avoid unsafe operations in child contexts and must preserve close-on-exec, signal-mask, and file-action ordering semantics.

## Test/build signals
- Build signal: compiling `sources/musl/src/process/system.c` with its included headers exercises whether extracted prototypes, macros, and conditional syscall paths remain consistent.
- Conformance signal: cover the referenced ABI constants/flags (`POSIX_SPAWN_SETSIGDEF`, `POSIX_SPAWN_SETSIGMASK`) through success and failure cases.
- Runtime signal: process tests should verify success, failing execs, signal masks/defaults, descriptor actions, wait statuses, and architecture-specific syscall availability where relevant.
