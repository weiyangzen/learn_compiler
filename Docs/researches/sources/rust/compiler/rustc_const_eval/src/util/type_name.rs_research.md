# Research: sources/rust/compiler/rustc_const_eval/src/util/type_name.rs

## Purpose

`type_name.rs` implements the const-eval version of `std::any::type_name`, formatting a `Ty` into a stable human-readable path without verbose compiler-internal detail.

## Important APIs/Data Structures

- `TypeNamePrinter` stores `TyCtxt` and the accumulating `String` path.
- It implements `Printer`, `PrettyPrinter`, and `fmt::Write`.
- `type_name` constructs the printer, calls `print_type`, and returns the accumulated path.

## Control Flow

Primitive and identity-less types are delegated to the pretty-printer. Params, inference variables, placeholders, bounds, and errors are normalized to `_`. ADTs, function definitions, projections, opaque types, closures, coroutine closures, and coroutines print their definition paths and generic arguments. Region printing collapses most regions and prints bound regions as `'_`; coroutine call-kind suffixes are appended only when the actual kind differs from the default.

## Dependencies

The implementation depends on `rustc_middle::ty::print` traits, `TyCtxt`, `GenericArg`, HIR definition path data, interned ADT data, and standard `fmt::Write`.

## Integration Points

It backs user-visible type-name computation during const evaluation and is re-exported by `util/mod.rs`.

## Risks

The printer deliberately hides verbose information and many generic placeholders, so it is not suitable for diagnostics requiring exact compiler-internal identity. New `TyKind` or alias kinds must be added or they can hit `bug!` arms.

## Test/Build Signals

Signals include type-name UI tests, builds catching `TyKind` exhaustiveness changes, and const-eval tests for closures, coroutines, dyn types, erased lifetimes, and generic arguments.
