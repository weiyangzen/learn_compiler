# Research: sources/rust/src/tools/clippy/clippy_lints/src/casts/cast_ptr_alignment.rs

## Purpose
This file implements `CAST_PTR_ALIGNMENT`, warning when a raw pointer is cast to a pointee type with stricter alignment.

## Important APIs/data structures
It exposes `check` for `as` casts and `check_cast_method` for pointer `.cast::<T>()` calls. `lint_cast_ptr_alignment` computes layouts and alignment comparisons. `is_used_as_unaligned` suppresses cases immediately consumed by unaligned read/write APIs.

## Control flow
Both explicit casts and method casts resolve source and target pointer types, get pointee layouts through `LayoutOf`, and compare ABI alignments. The lint skips `c_void`, zero-sized source pointees, layout failures, and immediate unaligned operations. Otherwise it emits a diagnostic showing the source and target alignments.

## Dependencies
The file depends on rustc layout queries, HIR method calls and generic args, raw pointer type matching, diagnostic symbols for unaligned operations, and Clippy type utilities.

## Integration points
`casts/mod.rs` calls `check` inside the explicit-cast branch and `check_cast_method` for all expressions, so both `as` and `.cast()` forms are covered.

## Risks
Alignment safety can depend on runtime checks not visible in HIR, so this lint can be conservative or noisy. Layout queries may fail for generic or opaque pointees. Immediate unaligned-operation suppression only handles local parent patterns.

## Test/build signals
Tests should cover stricter and looser alignment casts, `.cast::<T>()`, `c_void`, ZSTs, generic/layout-failure cases, and `read_unaligned`/`write_unaligned` suppression.
