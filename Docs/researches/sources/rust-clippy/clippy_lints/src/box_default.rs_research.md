# Research: sources/rust-clippy/clippy_lints/src/box_default.rs

## Purpose

`box_default.rs` implements `BOX_DEFAULT`, replacing `Box::new(Default::default())` or equivalent typed defaults with `Box::default()`.

## Important APIs/Data Structures

The pass is `BoxDefault`. Helpers include `is_plain_default`, `is_local_vec_expn`, `InferVisitor`, and `given_type`. The lint uses lang item matching for `OwnedBox`, diagnostic item matching for `default_fn`, and type-signature inference via `expr_sig`.

## Control Flow

`check_expr` matches a `Box::new(arg)` call where `arg` is itself a call, the expression is not from an external macro, and the argument context matches or comes from a local `vec!` expansion. It lints when the argument is exactly `Default::default()` without generic args, or when the surrounding context gives a concrete type and the argument is default-equivalent. The suggestion replaces the whole expression with `Box::default()`.

## Dependencies

Dependencies include Clippy diagnostics, macro backtrace utilities, resolution helpers, default-equivalence checks, symbols, rustc HIR visitors and type nodes, lint context, lang items, and spans.

## Integration Points

This style lint is a late expression pass. It relies on type information and local syntax context to avoid changing ambiguous or macro-owned code.

## Risks

Risks include type inference changes when the boxed type is not explicit. `InferVisitor` rejects inferred, opaque, or trait-object types in explicit annotations, and `given_type` checks let statements or call argument signatures to reduce that risk.

## Test/Build Signals

Build signals are successful registration and access to lang items. Tests should cover plain `Default::default`, `T::default` equivalents with type context, inferred types, `vec!` macro expansion, external macros, function argument context, and generic defaults.
