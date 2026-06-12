# Research: sources/llvm-project/polly/lib/External/isl/isl_ctx.c

## Purpose

`isl_ctx.c` implements ISL context allocation, lifetime, error reporting, operation quotas, allocation wrappers, option lookup/parsing, and small status/boolean helpers. The context is the shared owner for options, caches, common integer constants, statistics, and the last error state.

## Important APIs and Data Structures

- Status helpers: `isl_stat_non_error_bool()`, `isl_stat_non_null()`, `isl_bool_not()`, and `isl_bool_ok()`.
- Operation/allocation helpers: `isl_ctx_next_operation()`, `isl_malloc_or_die()`, `isl_calloc_or_die()`, and `isl_realloc_or_die()`.
- Error APIs: `isl_ctx_set_full_error()`, `isl_handle_error()`, `isl_ctx_last_error()`, `isl_ctx_last_error_msg()`, `isl_ctx_last_error_file()`, `isl_ctx_last_error_line()`, `isl_ctx_reset_error()`, and `isl_ctx_set_error()`.
- Lifetime APIs: `isl_ctx_alloc_with_options()`, `isl_ctx_alloc()`, `isl_ctx_ref()`, `isl_ctx_deref()`, and `isl_ctx_free()`.
- Option/quota APIs: `isl_ctx_peek_options()`, `isl_ctx_options()`, `isl_ctx_parse_options()`, `isl_ctx_set_max_operations()`, `isl_ctx_get_max_operations()`, and `isl_ctx_reset_operations()`.
- Abort APIs: `isl_ctx_abort()`, `isl_ctx_resume()`, and `isl_ctx_aborted()`.
- Main data structure is `struct isl_ctx` declared in `isl_ctx_private.h`.

## Control Flow

Allocation starts from user-provided options or default ISL options, allocates the context, initializes the id hash table, stats, common `isl_int` constants, block caches, operation counters, and error state. Context free refuses to proceed while referenced objects remain, optionally prints stats, clears hash/caches/integers/options, and releases memory.

Every checked allocation first calls `isl_ctx_next_operation()`, which enforces explicit aborts and `max_operations` quota before incrementing the operation count. Error handling stores full error metadata and then follows the configured `on_error` policy: warn, continue, or abort.

## Dependencies

This file depends on `isl_ctx_private.h`, block-cache support, ISL vector/integer facilities, generated options (`isl_options_private.h`), hash tables, argument parsing, and standard C allocation/stdio/abort facilities.

## Integration Points

Almost all ISL objects carry or derive an `isl_ctx`, so these routines underpin allocation, diagnostics, quota enforcement, option discovery, and cancellation across the library. Nested option lookup connects user argument trees to ISL's internal option block.

## Risks

The context is not protected by locks here, so reference counts, error state, caches, and operation counters assume ISL's normal threading ownership discipline. Allocation wrappers increment operation counts, so code that bypasses them may ignore quotas. `isl_ctx_free()` reports an invalid error instead of freeing when live references remain, which can leak intentionally to avoid use-after-free.

## Test and Build Signals

Build signals include successful linkage with options, args, hash-table, and block-cache modules. Runtime signals include correct default and nested option allocation, accurate last-error metadata, quota-triggered `isl_error_quota`, abort/resume behavior, no leaks on allocation failure paths, and refusal to free a context with outstanding references.
