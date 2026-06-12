# Research: sources/rust-clippy/clippy_lints/src/casts/ptr_cast_constness.rs

## Purpose

`ptr_cast_constness.rs` implements `PTR_CAST_CONSTNESS`, preferring explicit pointer constness conversion APIs over `as` casts or null-pointer cast methods.

## Important APIs/Data Structures

Entries are `check(cx, expr, cast_from_expr, cast_from, cast_to, msrv)` and `check_null_ptr_cast_method(cx, expr)`. The module uses pointer mutability, erased-region checks, null constructor diagnostic names, `std_or_core`, and `msrvs::POINTER_CAST_CONSTNESS`.

## Control Flow

`check` matches raw pointer casts where source and target pointee types are equal but mutability differs. Null constructors cast to the opposite constness are rewritten directly to `ptr::null` or `ptr::null_mut`. Otherwise, when MSRV allows it, the cast becomes `.cast_const()` or `.cast_mut()`, with a special case for nested casts to `*const _` or `*mut _`. `check_null_ptr_cast_method` similarly rewrites `null().cast_mut()` and `null_mut().cast_const()`.

## Dependencies

Dependencies include Clippy diagnostics, MSRV helpers, source snippets, `Sugg`, std/core path selection, symbols, rustc HIR expressions and qpaths, type APIs, and type visitability.

## Integration Points

The casts dispatcher invokes explicit constness checks for cast expressions and method-based null checks for all expressions.

## Risks

Risks include erased regions, nested inferred pointer casts, and preserving std versus core paths. The null-constructor rewrite depends on detecting turbofish text in the original snippet.

## Test/Build Signals

Build signals are successful use of pointer constness APIs. Tests should cover `*const T as *mut T`, `*mut T as *const T`, null and null_mut casts, `.cast_mut()` and `.cast_const()` on nulls, nested inferred casts, regions, and MSRV gating.
