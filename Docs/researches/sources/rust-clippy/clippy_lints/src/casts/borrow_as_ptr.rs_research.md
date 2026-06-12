# Research: sources/rust-clippy/clippy_lints/src/casts/borrow_as_ptr.rs

## Purpose

`borrow_as_ptr.rs` implements `BORROW_AS_PTR`, suggesting raw reference syntax or pointer macros instead of borrowing solely to cast to a raw pointer.

## Important APIs/Data Structures

Entries are `check(cx, expr, cast_expr, cast_to, msrv)` for explicit `as` casts and `check_implicit_cast(cx, expr)` for implicit reference-to-raw-pointer coercions. It uses `Msrv`, `&raw` availability, pointer macro fallback, expression adjustments, and parent-expression checks.

## Control Flow

`check` matches `&place as *const T` or `&mut place as *mut T`, rejects trait-object targets, temporaries, proc macros, and allowed lint contexts, then suggests `&raw const/mut place` when available or `core/std::ptr::addr_of(_mut)!(place)` for older MSRVs. `check_implicit_cast` looks for address-of expressions whose type adjustments dereference then borrow as a raw pointer and suggests inserting `&raw const/mut`.

## Dependencies

Dependencies include Clippy diagnostics, MSRV utilities, source snippets, suggestion parenthesis helpers, parent-expression and temporary checks, lint allowance checks, rustc HIR borrow/type nodes, and type adjustments.

## Integration Points

The casts dispatcher calls explicit checks for cast expressions and implicit checks for all expressions when `RAW_REF_OP` is available. It coordinates with `REF_AS_PTR` so only one pointer-reference lint is emitted.

## Risks

Risks include changing temporary lifetime or creating raw pointers to invalid places. The file avoids temporary pointees and proc macros, and adjusts replacement spans to avoid breaking surrounding parentheses.

## Test/Build Signals

Build signals are successful use of type adjustment APIs. Tests should cover explicit immutable and mutable borrows, implicit coercions, raw-ref MSRV and fallback macros, temporaries, trait-object pointers, parenthesized casts, and lint-allowed spans.
