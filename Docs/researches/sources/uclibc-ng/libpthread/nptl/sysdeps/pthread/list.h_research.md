# Research: sources/uclibc-ng/libpthread/nptl/sysdeps/pthread/list.h

## Purpose
Supplies internal libc/NPTL helper macros or data structures for locking, thread-specific data, list linkage, allocation limits, stdio locks, or malloc integration.

## Important APIs/data structures
Functions present: `list_add`, `list_del`, `list_splice. Key macros/constants: _LIST_H`, `LIST_HEAD`, `INIT_LIST_HEAD`, `list_entry`, `list_for_each`, `list_for_each_prev`, `list_for_each_prev_safe. Visible types/structures: list_head`.

## Control flow
Control flow is macro-expanded at call sites; depending on `_LIBC`, shared-library, or pthread availability macros, operations dispatch to low-level futex locks or pthread entry points.

## Dependencies
Local includes/dependencies: none directly visible.

## Integration points
Included by libc, libpthread, malloc, stdio, and runtime-loader code that need thread-aware internal synchronization without exposing implementation details.

## Risks
Macro dispatch differs between libc, libpthread, rtld, and non-libc builds; a change can compile but alter locking behavior in only one build mode.

## Test/build signals
Build signal is successful preprocessing/compilation of this 102-line file in the relevant NPTL configuration; targeted runtime coverage depends on the caller subsystem described above.
