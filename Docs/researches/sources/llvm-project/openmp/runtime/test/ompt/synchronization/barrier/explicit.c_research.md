# Research: sources/llvm-project/openmp/runtime/test/ompt/synchronization/barrier/explicit.c

## Purpose

Validates OMPT synchronization-region reporting for an explicit `#pragma omp barrier` inside a two-thread parallel region. The test ensures libomp emits explicit barrier begin/end plus wait begin/end callbacks for both master and worker, followed by the implicit parallel barrier with stable parallel/task IDs and appropriate code pointers.

## Important APIs/Data Structures

- `#pragma omp parallel num_threads(2)` supplies the team context where applicable.
- The OpenMP construct under test creates either an explicit barrier or an implicit workshare/parallel barrier.
- `print_current_address()` or `print_fuzzy_address()` from `callback.h` ties callback `codeptr_ra` values back to source locations.
- FileCheck variables bind master and worker thread IDs, task IDs, and return addresses.

## Control Flow

The program executes a small parallel or worksharing construct, performs minimal work to keep the compiler from deleting the construct, then prints an address near the synchronization point. The callback tool reports `ompt_callback_sync_region` and `ompt_callback_sync_region_wait` begin/end events. The sorted tests compare master and worker output separately where two threads are used.

## Dependencies

Requires OMPT support, `callback.h`, `<omp.h>`, lit, FileCheck, and `%sort-threads` for multi-threaded variants. Some files mark older GCC versions or GCC-specific behavior unsupported/XFAIL.

## Integration Points

These files are focused regression tests for the common OMPT sync-region callback path used by barriers, workshares, and parallel-region teardown. They also validate helper output consumed by broader parallel and task tests.

## Risks

Barrier callback order can vary between master and worker threads, and worker code pointers may legitimately be null at parallel teardown. Compiler optimization can also merge adjacent barriers, so some tests add intervening work or critical sections.

## Test/Build Signals

A pass means callback registration succeeds, `NULL_POINTER` is printed, the expected sync-region and wait events appear with matching begin/end IDs, and code-pointer or fuzzy-address checks match the construct under test.
