# Research: sources/rust-clippy/tests/ui/used_underscore_binding.rs

## Purpose
Exercises detection of using bindings whose names start with a single underscore, including parameters, local bindings captured by macros, struct fields, and awaited expressions, while proving that derives and true unused underscore bindings remain accepted.

## Important APIs/Data Structures
Primary lint: `clippy::used_underscore_binding`. `prefix_underscore`, `in_macro_or_desugar`, `StructFieldTest`, `UnderscoreInStruct`, `PhantomField`, `AllowedField`, `ExpectedField`, the local `test_macro!`, and the auxiliary derive crate `proc_macro_derive`.

## Control Flow
`main` calls targeted helper functions. Expected diagnostics appear where underscore-prefixed values are read or mutated, while unused bindings, double-underscore names, non-variable items, derive-generated code, `allow`, and `expect` paths are kept as controls.

## Dependencies
Depends on the Clippy UI harness, an auxiliary proc macro derive, `std::fmt`, and `std::marker::PhantomData`.

## Integration Points
Validates the lint across HIR produced by normal code, macro expansion, derive expansion, async lowering, field access, and lint-level attributes.

## Risks
Overbroad matching can flag generated code or intentionally unused variables; underbroad matching can miss field accesses or macro-origin uses.

## Test/Build Signals
Run through `cargo uitest` or `TESTNAME=used_underscore_binding cargo uitest`; `//~` comments encode expected diagnostics.
