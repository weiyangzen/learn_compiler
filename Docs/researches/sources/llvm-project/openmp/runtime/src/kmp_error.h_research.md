# Research: sources/llvm-project/openmp/runtime/src/kmp_error.h

## Purpose

`kmp_error.h` declares the runtime consistency-checking API implemented by `kmp_error.cpp`. It provides C-linkage functions for construct-stack allocation, OpenMP construct push/check/pop operations, and fatal construct-specific diagnostics.

The header is used by runtime subsystems that need to validate OpenMP nesting rules when consistency checking is enabled.

## Important APIs and Data Structures

- `__kmp_error_construct` reports an error involving one construct type and source location.
- `__kmp_error_construct2` reports an error involving a current construct and a previously stacked construct.
- `__kmp_allocate_cons_stack` and `__kmp_free_cons_stack` manage the per-thread construct stack.
- `__kmp_push_parallel`, `__kmp_push_workshare`, and `__kmp_push_sync` record construct entry.
- `__kmp_check_workshare`, `__kmp_check_sync`, and `__kmp_check_barrier` validate construct entry without necessarily pushing a new record.
- `__kmp_pop_parallel`, `__kmp_pop_workshare`, and `__kmp_pop_sync` validate and record construct exit.
- `enum cons_type`, `struct cons_data`, `struct cons_header`, `ident_t`, `kmp_user_lock_p`, and `kmp_uint32` are required runtime types declared elsewhere.

## Control Flow

The header itself declares the legal operations; implementation flow lives in `kmp_error.cpp`. A typical checked construct calls a `check` function, then a `push` function on entry, and a `pop` function on exit. Some runtime paths call combined push routines that perform the relevant checks internally.

For dynamic-lock builds, `__kmp_push_sync` and `__kmp_check_sync` take an extra `kmp_uint32` sequence argument so lock ownership can be checked precisely. Non-dynamic-lock builds use the shorter signature.

## Dependencies

The header includes `kmp_i18n.h` for localized message identifier types. It assumes core runtime types such as `ident_t`, `cons_type`, `cons_data`, `cons_header`, and lock types are visible from surrounding includes, usually through `kmp.h`.

It uses `extern "C"` guards to expose unmangled symbols to C and C++ runtime code.

## Integration Points

The declarations are consumed by dispatch, ordered, parallel, worksharing, barrier, reduction, and lock/critical-section runtime paths. They integrate with per-thread construct-stack storage held on runtime thread descriptors.

Diagnostics integrate through `kmp_i18n.h` message identifiers passed to the error-construction functions.

## Risks

- Signature mismatches under `KMP_USE_DYNAMIC_LOCK` will produce compile or link failures across files that push or check sync constructs.
- The header has implicit dependencies on types not declared here. Include-order changes can break consumers.
- These functions often terminate execution on errors. Callers must not use them as recoverable validation APIs.
- The return value of `__kmp_pop_workshare` is meaningful: callers use it to update current pushed-workshare state.

## Test and Build Signals

Build signals should include both dynamic-lock and non-dynamic-lock configurations. Consumers such as dispatch and lock code should compile without prototype mismatches.

Runtime tests should enable consistency checking and exercise valid/invalid construct nesting, especially ordered loops and named critical sections.

No build or test command was run for this report; the file was inspected directly.
