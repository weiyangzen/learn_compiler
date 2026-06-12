# Research: sources/llvm-project/polly/lib/External/isl/isl_ctx_private.h

## Purpose

`isl_ctx_private.h` defines the private layout of `struct isl_ctx` and declares internal context helpers used by ISL implementation files. It is the shared internal contract for context-owned options, caches, integer constants, error state, abort state, and operation quotas.

## Important APIs and Data Structures

- `struct isl_ctx` fields include `ref`, `stats`, option ownership flags, user args/options, cached integer constants (`zero`, `one`, `two`, `negone`, `normalize_gcd`), block cache state, `id_table`, last-error metadata, abort flag, operation counter, and maximum operation quota.
- Internal functions: `isl_ctx_next_operation()` and `isl_ctx_set_full_error()`.
- Depends on public `isl/ctx.h` and `isl_blk.h` for context types, block-cache constants, and integer/hash-table declarations.

## Control Flow

The header does not implement control flow, but it defines the state consumed by `isl_ctx.c`: allocations and expensive operations advance `operations`, abort/quota checks use `abort` and `max_operations`, and error-reporting paths update `error`, `error_msg`, `error_file`, and `error_line`.

## Dependencies

The structure embeds `isl_int` values, `struct isl_blk` cache entries, an `isl_hash_table`, `struct isl_options`, `struct isl_args`, and `struct isl_stats`. Any translation unit including this header becomes tied to private context internals.

## Integration Points

This header is included by internal modules that need direct context fields, including allocation macros, LP/hull code, id creation, caches, and option-sensitive algorithms. It bridges the public opaque `isl_ctx` API with ISL implementation internals.

## Risks

Changing this layout affects all private users and may break ABI assumptions inside the bundled ISL copy. Direct field access bypasses validation wrappers, so callers must preserve invariants such as static lifetime for error strings, initialized `isl_int` constants, and valid block/hash-table state.

## Test and Build Signals

Build signals include full ISL recompilation after any layout change. Runtime signals include stable context allocation/free, correct cache cleanup, preserved common integer constants, correct id-table behavior, and accurate abort/quota/error reporting.
