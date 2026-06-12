# Research: sources/musl/src/process/posix_spawn_file_actions_addchdir.c

## Purpose
Implements one `posix_spawn_file_actions_*` API for constructing or destroying the file-action list consumed by the core spawn engine. The source is 18 lines and belongs to the `process` portion of the requested subset.

## Important APIs/data structures
- `posix_spawn_file_actions_addchdir_np`: `int posix_spawn_file_actions_addchdir_np(posix_spawn_file_actions_t *restrict fa, const char *restrict path)`.
- Data structures declared or shaped here: `fdop`.

## Control flow
- Control flow is intentionally small: validate/adapt arguments if needed, call the underlying helper or syscall, and return the result directly.

## Dependencies
- Included headers: `<spawn.h>`, `<stdlib.h>`, `<string.h>`, `<errno.h>`, `"fdop.h"`.
- Observable helper/library calls: `malloc`, `strcpy`, `strlen`.
- Memory-management calls present: `malloc`.

## Integration points
- Integrates with libc process-control APIs and the kernel process/syscall ABI; shell, spawn, and test harness code rely on these wrappers for child creation and status collection.

## Risks
- Process code is sensitive to async-signal-safety, cancellation state, file-descriptor inheritance, signal masks, and architecture-specific syscall ABI details.
- Allocation and cleanup paths must be audited for leaks, double frees, and correct partial-result cleanup on early errors.
- Error mapping is ABI-visible; incorrect `errno`, `h_errno`, `EAI_*`, `REG_*`, or status propagation will surface in conformance tests.
- Fork/spawn/exec paths must avoid unsafe operations in child contexts and must preserve close-on-exec, signal-mask, and file-action ordering semantics.

## Test/build signals
- Build signal: compiling `sources/musl/src/process/posix_spawn_file_actions_addchdir.c` with its included headers exercises whether extracted prototypes, macros, and conditional syscall paths remain consistent.
- Runtime signal: process tests should verify success, failing execs, signal masks/defaults, descriptor actions, wait statuses, and architecture-specific syscall availability where relevant.
