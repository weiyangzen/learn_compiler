# Research: sources/musl/src/process/fdop.h

## Purpose
Implements `fdop.h` as part of the musl process creation, exec, spawn, and wait surface, with behavior inferred from its listed source only. The source is 17 lines and belongs to the `process` portion of the requested subset.

## Important APIs/data structures
- Header-only contract: this file exposes declarations, constants, and structure layouts consumed by companion implementation files.
- Data structures declared or shaped here: `fdop`.
- Important macros/constants: `FDOP_CLOSE`, `FDOP_DUP2`, `FDOP_OPEN`, `FDOP_CHDIR`, `FDOP_FCHDIR`, `malloc`, `calloc`, `realloc`, `free`.

## Control flow
- Control flow is intentionally small: validate/adapt arguments if needed, call the underlying helper or syscall, and return the result directly.

## Dependencies
- The file has minimal explicit dependencies beyond the C/assembly ABI visible in its source.

## Integration points
- Integrates with libc process-control APIs and the kernel process/syscall ABI; shell, spawn, and test harness code rely on these wrappers for child creation and status collection.

## Risks
- Process code is sensitive to async-signal-safety, cancellation state, file-descriptor inheritance, signal masks, and architecture-specific syscall ABI details.
- Fork/spawn/exec paths must avoid unsafe operations in child contexts and must preserve close-on-exec, signal-mask, and file-action ordering semantics.

## Test/build signals
- Build signal: compiling `sources/musl/src/process/fdop.h` with its included headers exercises whether extracted prototypes, macros, and conditional syscall paths remain consistent.
- Runtime signal: process tests should verify success, failing execs, signal masks/defaults, descriptor actions, wait statuses, and architecture-specific syscall availability where relevant.
