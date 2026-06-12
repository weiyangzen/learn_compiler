# Research: sources/rust/src/tools/clippy/clippy_lints/src/casts/zero_ptr.rs

## Purpose
This file implements `ZERO_PTR`, replacing `0 as *const T` or `0 as *mut T` with `ptr::null` or `ptr::null_mut`.

## Important APIs/data structures
`check(cx, expr, from, to, msrv)` inspects integer literal sources, HIR pointer targets, mutability, const context, and available `std` or `core` paths.

## Control flow
The checker requires a raw pointer target and an integer literal source equal to zero. It chooses `null` or `null_mut` from target mutability and emits a suggestion with an explicit turbofish when target pointee syntax is available and not inferred. MSRV and const-context constraints determine whether the suggested API is valid.

## Dependencies
It depends on Clippy integer literal detection, const-context detection, `std_or_core`, source text helpers, MSRV constants, rustc HIR pointer types, and diagnostics.

## Integration points
`casts/mod.rs` calls this for explicit casts before manual dangling pointer detection, so zero is handled separately from non-zero aligned dangling pointers.

## Risks
Const contexts and old MSRVs can make `ptr::null` suggestions invalid. Inferred pointer targets may require omitting type arguments. Non-literal zero expressions are intentionally outside scope.

## Test/build signals
Tests should cover const and mut pointer targets, inferred and explicit pointee types, const contexts, no-std, nonzero literals, zero expressions, and MSRV behavior.
