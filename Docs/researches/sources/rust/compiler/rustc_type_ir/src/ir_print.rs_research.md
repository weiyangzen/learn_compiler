# Research: sources/rust/compiler/rustc_type_ir/src/ir_print.rs

## Purpose

`ir_print.rs` delegates formatting of type-IR values to the active interner. This keeps generic data structures independent of concrete naming and diagnostic policy while still giving them `Display` and selected `Debug` implementations.

## Important APIs/Data Structures

- `IrPrint<T>` requires `print` and `print_debug` functions.
- `define_display_via_print!` implements `Display` for many interner-parametric types.
- `define_debug_via_print!` implements `Debug` through `IrPrint::print_debug` for selected types.
- Additional generic `Display` impls cover `OutlivesPredicate<I, T>`, `Binder<I, T>`, and `Placeholder<I, T>`.
- The nightly-only `into_diag_arg_impls` module converts selected IR values into diagnostic arguments.

## Control Flow

Formatting dispatch is direct: each `fmt` implementation calls the corresponding `IrPrint` method on `I`. Diagnostic argument conversion stringifies through `to_string` or `format!("{:?}")`, and binder diagnostics skip the binder before conversion.

## Dependencies

The module depends on many core type-IR structures (`TraitRef`, `AliasTerm`, `FnSig`, `PatternKind`, predicates, binders, placeholders) and optional nightly diagnostic crates.

## Integration Points

`Interner` inherits many `IrPrint<T>` bounds, making formatting part of the interner contract. Predicate and alias structures in `predicate.rs` rely on these impls for user-facing display and debug output without embedding rustc-specific path rendering.

## Risks

Formatting bugs can become diagnostic regressions rather than type-system bugs. Because the interner controls output, generic code must not assume a particular string form. Nightly diagnostic conversions also risk accidentally exposing debug-oriented formatting where stable display text is expected.

## Test/Build Signals

Signals include diagnostics UI tests, pretty-printing tests for trait refs, projections, binders, placeholders, function signatures, pattern kinds, and compile checks for interner implementations satisfying all `IrPrint` bounds.
