# Research: sources/llvm-project/openmp/runtime/test/ompt/parallel/repeated_calls.c

## Purpose

Checks that repeated calls to the same outlined function produce stable OMPT return-address reporting. The first and second calls to `foo` should emit the same `codeptr_ra`, while `bar` emits its own parallel begin.

## Important APIs/Data Structures

- `USE_PRIVATE_TOOL` selects local OMPT callbacks in the file.
- `foo()` uses `#pragma omp parallel num_threads(2)` plus `#pragma omp atomic`.
- `bar()` uses `#pragma omp parallel num_threads(2)` plus `#pragma omp critical`.
- Private callbacks register `ompt_callback_thread_begin` and `ompt_callback_parallel_begin`.

## Control Flow

`main` calls `foo`, `bar`, and `foo` again. The private OMPT tool assigns thread and parallel IDs and prints only thread-begin and parallel-begin details. FileCheck captures the return address from the first `foo` and requires the second `foo` callback to reuse it.

## Dependencies

Requires OMPT, `callback.h`, private tool support, and FileCheck. It depends on compiler codegen giving stable return addresses for repeated calls to the same noinline function.

## Integration Points

Tests callback registration through a file-local OMPT tool instead of the default callback implementations, and validates runtime/codegen integration for `codeptr_ra` stability.

## Risks

Inlining or code folding would break the premise, so `foo` and `bar` are marked noinline. The local variable `y` is intentionally uninitialized for computation purposes because only callback side effects matter.

## Test/Build Signals

Passing means callback registration succeeds, `NULL_POINTER` is printed, and FileCheck sees identical `codeptr_ra` for both `foo` parallel regions with a distinct intervening `bar` parallel begin.
