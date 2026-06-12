# Research: sources/rust-clippy/tests/ui/no_effect.rs

## Purpose

`sources/rust-clippy/tests/ui/no_effect.rs` is a Rust Clippy UI test for statements and expressions with no observable effect. It configures the local lint set with crate attributes and inline compiletest annotations so the UI harness can verify when `no_effect` should warn, when it should stay silent, and how suggestions interact with surrounding Rust syntax.

## Important APIs and Data Structures

- Target behavior: statements and expressions with no observable effect; focus area: expression statements, drops, operators, closures, async, replacements, and return contexts.
- Lint configuration references: `clippy::no_effect_underscore_binding, clippy::deref_addrof, clippy::redundant_field_names, clippy::uninlined_format_args, clippy::unnecessary_struct_initialization, clippy::useless_vec, clippy::no_effect`.
- Local declarations: fn items: shl, neg, drop, get_number, get_struct, get_drop_struct, unsafe_fn, call_once, main, n and 1 more; struct items: Cout, Tuple, Struct, DropStruct, DropTuple, FooString, GreetStruct1, GreetStruct2, GreetStruct3, MyStruct and 2 more; enum items: Enum, DropEnum; union items: Union.
- Special coverage signals: nightly feature gates, unsafe-code coverage.

## Control Flow

`main` drives the primary diagnostic matrix; for-loops exercise iterator/range behavior. The file intentionally mixes positive examples with permitted or boundary examples so the lint can distinguish real no effect cases from lookalikes. Diagnostic anchors appear beside the expressions or declarations that should trigger.

## Dependencies

standard/core imports: use std::fmt::Display, use std::ops::{Neg, Shl}.

## Integration Points

The file integrates with Clippy compiletest as a UI fixture: crate-level lint attributes enable or suppress lints, `//~` annotations mark expected diagnostics, and ordinary Rust declarations provide the compiler context needed by the lint.

## Risks

diagnostic spans must stay aligned with the `//~` anchors negative examples protect against over-eager linting unsafe blocks and raw operations should not be rewritten past semantic boundaries embedded issue/regression comments indicate historically fragile behavior

## Test and Build Signals

Success signal: compiling this 277-line UI fixture under Clippy emits the expected `no_effect`-related diagnostics at 27 inline marker(s). Allow attributes (2) suppress neighboring lints so this file remains focused on its target behavior. Additional build signals come from nightly feature gates, unsafe-code coverage.
