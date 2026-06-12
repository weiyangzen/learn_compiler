# Research: sources/llvm-project/polly/lib/External/isl/include/isl/ctx.h

## Purpose
`ctx.h` defines the core public context and error-status interface for isl. The comments establish `isl_ctx` as the allocation, option, cache, and operation-quota owner used by nearly all isl APIs, with the important constraint that objects created in one context should not be used in another.

## Important APIs/Data Structures
The file declares `struct isl_ctx` as opaque and exposes the `isl_ctx` typedef. It defines status types `isl_stat`, `isl_bool`, and `isl_size`, plus `enum isl_error` values such as allocation, invalid input, quota, unsupported, and internal errors. `struct isl_stats` currently carries `gbr_solved_lps`. Allocation helpers include `isl_malloc_or_die`, `isl_calloc_or_die`, `isl_realloc_or_die`, and typed macros such as `isl_alloc_type` and `isl_alloc_array`. Error helpers include `isl_handle_error`, `isl_die`, and `isl_assert`. Context APIs cover allocation, reference management, option parsing/peeking, abort/resume state, operation quotas, and last-error inspection/reset.

## Control Flow
Most consuming isl APIs receive an `isl_ctx *` either directly or through objects allocated from a context. The allocation macros route through the context-aware allocation functions. Failure handling is centralized through `isl_die`, which records or handles an `enum isl_error` and then executes caller-provided cleanup or return code. The option accessor macros generate `get`, `set`, and append functions by first calling an `isl_ctx_peek_*` function and failing through `isl_die` if the context does not carry the expected option block.

## Dependencies
The header depends on standard C headers `stdio.h`, `stdlib.h`, and `string.h`, plus `isl/arg.h` for option parsing support. It also defines ownership/export annotations such as `__isl_give`, `__isl_take`, and `__isl_export` when they are not provided by another compilation environment.

## Integration Points
This header is a foundation for the other files in this work item: `fixed_box.h`, `hash.h`, `hmap.h`, and the generated map headers all include or rely on `isl_ctx`. The `ISL_CTX_*` macros integrate isl option structs with context-owned option storage. The C++ guard preserves a C ABI for C++ consumers.

## Risks
The context is documented as single-thread only, and cross-context object use is invalid. Many macros evaluate arguments in ordinary C macro style, so callers need to avoid side-effecting expressions where repeated evaluation would matter. The allocation macros compute byte counts with `(n) * sizeof(type)` and depend on lower-level allocation routines for any overflow behavior. `isl_die` executes arbitrary code supplied by the caller, so cleanup paths must be correct at each call site.

## Test/Build Signals
A basic build signal is successful inclusion from C and C++ translation units and successful macro expansion for generated option accessors. Behavioral tests should cover `isl_stat_non_null`, boolean helpers, context allocation/free, option parsing/peeking, operation quota setters/getters, abort/resume state, and last-error reporting. Downstream compile failures in most isl headers often surface regressions here because this file supplies the core annotations, status types, allocation macros, and context typedef.
