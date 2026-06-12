# Research: sources/rust-clippy/clippy_lints/src/loops/empty_loop.rs

## Purpose
This small submodule implements `EMPTY_LOOP`, warning on `loop {}` bodies that waste CPU cycles without blocking, sleeping, panicking, or doing useful work.

## Important APIs/data structures
The only entry point is `check(cx, expr, loop_block)`. It uses the loop `Expr` and its HIR `Block` to inspect body statements and trailing expression state. It also checks parent HIR attributes to avoid compiler-generated intrinsic function bodies.

## Control flow
The checker first finds the loop parent. If the parent is a function item marked with `#[rustc_intrinsic]`, the lint returns because rustc lowering expands intrinsic bodies into empty loops. It then verifies that the loop block has no statements and no expression and that the loop is not inside a panic handler. The help text differs between `no_std` and `std` crates.

## Dependencies
It depends on `span_lint_and_help`, `is_in_panic_handler`, `is_no_std_crate`, HIR node inspection, and rustc attribute lookup through `find_attr!(..., RustcIntrinsic)`.

## Integration points
`loops/mod.rs` calls this from the generic loop handling path for `ExprKind::Loop` with `LoopSource::Loop`. It runs alongside `while_let_loop` and `infinite_loop` checks.

## Risks
The check is intentionally syntactic and only recognizes completely empty bodies. It does not detect empty-looking loops hidden behind macros, comments, or no-op statements. Help text is advisory rather than a machine-applicable suggestion.

## Test/build signals
Tests should cover plain `loop {}`, non-empty loop bodies, panic handlers, intrinsic items, `std` versus `no_std` help text, and macro-expanded loops.
