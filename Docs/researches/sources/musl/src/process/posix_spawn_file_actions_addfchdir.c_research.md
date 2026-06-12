# Research: sources/musl/src/process/posix_spawn_file_actions_addfchdir.c

## Purpose
Implements one `posix_spawn_file_actions_*` API for constructing or destroying the file-action list consumed by the core spawn engine. The source is 18 lines and belongs to the `process` portion of the requested subset.

## Important APIs/data structures
- `posix_spawn_file_actions_addfchdir_np`: `int posix_spawn_file_actions_addfchdir_np(posix_spawn_file_actions_t *fa, int fd)`.
- Data structures declared or shaped here: `fdop`.

## Control flow
- Control flow includes about 3 visible branch/loop constructs, 3 returns, and 0 `goto` edges, so error exits and cleanup paths are part of the core behavior.

## Dependencies
- Included headers: `<spawn.h>`, `<stdlib.h>`, `<string.h>`, `<errno.h>`, `"fdop.h"`.
- Observable helper/library calls: `malloc`.
- Memory-management calls present: `malloc`.

## Integration points
- Integrates with libc process-control APIs and the kernel process/syscall ABI; shell, spawn, and test harness code rely on these wrappers for child creation and status collection.

## Risks
- Process code is sensitive to async-signal-safety, cancellation state, file-descriptor inheritance, signal masks, and architecture-specific syscall ABI details.
- Allocation and cleanup paths must be audited for leaks, double frees, and correct partial-result cleanup on early errors.
- Error mapping is ABI-visible; incorrect `errno`, `h_errno`, `EAI_*`, `REG_*`, or status propagation will surface in conformance tests.
- Fork/spawn/exec paths must avoid unsafe operations in child contexts and must preserve close-on-exec, signal-mask, and file-action ordering semantics.

## Test/build signals
- Build signal: compiling `sources/musl/src/process/posix_spawn_file_actions_addfchdir.c` with its included headers exercises whether extracted prototypes, macros, and conditional syscall paths remain consistent.
- Runtime signal: process tests should verify success, failing execs, signal masks/defaults, descriptor actions, wait statuses, and architecture-specific syscall availability where relevant.
