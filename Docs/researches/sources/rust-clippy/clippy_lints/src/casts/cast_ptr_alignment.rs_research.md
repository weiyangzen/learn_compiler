# Research: sources/rust-clippy/clippy_lints/src/casts/cast_ptr_alignment.rs

## Purpose

`cast_ptr_alignment.rs` implements `CAST_PTR_ALIGNMENT`, detecting raw pointer casts to pointee types with stricter ABI alignment.

## Important APIs/Data Structures

Entries are `check(cx, expr, cast_from, cast_to)` for `as` casts and `check_cast_method(cx, expr)` for pointer `.cast::<T>()` calls. Helper `lint_cast_ptr_alignment` compares layouts, and `is_used_as_unaligned` suppresses diagnostics for immediate unaligned reads/writes.

## Control Flow

`lint_cast_ptr_alignment` requires raw-pointer source and target types, successful layout computation, source alignment lower than target alignment, non-`c_void` source pointee, non-ZST source, and no immediate unaligned access use. `check_cast_method` extracts the generic target type from `.cast::<T>()` and delegates to the same logic.

## Dependencies

Dependencies include Clippy diagnostics and type helpers, parent-expression lookup, cfg-dependent type checks, symbols, rustc HIR expression/generic arg types, layout queries, and type APIs.

## Integration Points

The casts dispatcher calls explicit cast checks for `as` and method-call checks for all expressions, so this lint covers both cast syntaxes.

## Risks

Risks include layout-query failures, legitimate alignment assertions outside immediate unaligned APIs, and raw-pointer code that intentionally relies on runtime alignment. `c_void` and ZSTs are skipped because static alignment reasoning is weak there.

## Test/Build Signals

Build signals are successful use of layout queries. Tests should cover stricter and looser alignments, `c_void`, ZSTs, `.cast::<T>()`, `read_unaligned` and `write_unaligned` suppression, cfg-dependent targets, and volatile unaligned intrinsics.
