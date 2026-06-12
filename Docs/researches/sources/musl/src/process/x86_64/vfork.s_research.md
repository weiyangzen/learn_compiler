# Research: sources/musl/src/process/x86_64/vfork.s

## Purpose
Provides architecture-specific or fallback `vfork` entry behavior, handing off directly to the kernel process-creation syscall ABI. The source is 10 lines and belongs to the `process` portion of the requested subset.

## Important APIs/data structures
- `vfork`: `assembly global`.
- `vfork`: `assembly label`.

## Control flow
- Assembly control flow enters at the exported label, loads the architecture-specific syscall number/registers visible in the source, performs the kernel trap, then returns through the architecture ABI path.

## Dependencies
- The file has minimal explicit dependencies beyond the C/assembly ABI visible in its source.

## Integration points
- Integrates with libc process-control APIs and the kernel process/syscall ABI; shell, spawn, and test harness code rely on these wrappers for child creation and status collection.

## Risks
- Process code is sensitive to async-signal-safety, cancellation state, file-descriptor inheritance, signal masks, and architecture-specific syscall ABI details.
- Syscall ABI changes, time64 fallbacks, or architecture register conventions can silently break compatibility if prototypes and argument widening are changed.
- Fork/spawn/exec paths must avoid unsafe operations in child contexts and must preserve close-on-exec, signal-mask, and file-action ordering semantics.

## Test/build signals
- Build signal: compiling `sources/musl/src/process/x86_64/vfork.s` with its included headers exercises whether extracted prototypes, macros, and conditional syscall paths remain consistent.
- Runtime signal: process tests should verify success, failing execs, signal masks/defaults, descriptor actions, wait statuses, and architecture-specific syscall availability where relevant.
