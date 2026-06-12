# Research: sources/llvm-project/openmp/runtime/test/ompt/synchronization/test_nest_lock_parallel.c

## Purpose

Validates OMPT synchronization callback reporting for `omp_test_nest_lock()` while another thread owns the nested lock. The expected trace covers successful master nested-lock callbacks and a worker test wait without acquired callback and ties each event to the same wait ID or code pointer.

## Important APIs/Data Structures

- OpenMP runtime lock or synchronization APIs from `<omp.h>` are the primary surface under test.
- `callback.h` provides OMPT callback registration, `ompt_get_thread_data()`, and address-print helpers.
- `print_fuzzy_address()` and `print_current_address()` validate callback `codeptr_ra` values.
- FileCheck captures wait IDs and verifies callback ordering.

## Control Flow

The program initializes any needed lock state, executes the synchronization operation under test, prints an address immediately after each relevant call, and then releases or destroys state. FileCheck matches the OMPT mutex, flush, or synchronization callbacks in the same order as the source operations.

## Dependencies

Requires OMPT, `callback.h`, `<omp.h>`, and FileCheck. Parallel variants also use `%sort-threads`; some constructs are XFAIL or unsupported for GCC versions that do not route the construct through the runtime.

## Integration Points

These tests exercise the OMPT mutex and synchronization callback families used by libomp tools to observe critical regions, ordered regions, flushes, simple locks, and nested locks.

## Risks

Wait IDs are usually derived from lock object addresses and must remain stable for the lock lifetime. Test-lock failure behavior must not emit acquired callbacks. Compiler/runtime optimizations that bypass callbacks would invalidate the trace.

## Test/Build Signals

Passing output has no callback registration failures, prints `NULL_POINTER`, preserves a consistent wait ID across lifecycle events, and aligns each callback code pointer with the adjacent fuzzy/current address print.
