# Research: sources/rust-clippy/tests/ui/new_without_default.rs

## Purpose

`sources/rust-clippy/tests/ui/new_without_default.rs` is a Rust Clippy UI test for types with `new` constructors but no `Default` implementation. It configures the local lint set with crate attributes and inline compiletest annotations so the UI harness can verify when `new_without_default` should warn, when it should stay silent, and how suggestions interact with surrounding Rust syntax.

## Important APIs and Data Structures

- Target behavior: types with `new` constructors but no `Default` implementation; focus area: impl blocks, trait impls, generics, visibility, and derive opportunities.
- Lint configuration references: `clippy::missing_safety_doc, clippy::extra_unused_lifetimes, clippy::extra_unused_type_parameters, clippy::needless_lifetimes, clippy::new_without_default`.
- Local declarations: fn items: new, default, main, into_iter; struct items: Foo, Bar, Ok, Params, GenericsOk, LtOk, LtKo, Private, PrivateStruct, PrivateItem and 17 more; trait items: TraitWithNew; static/const items: N.
- Embedded intent/regression comments include: `see issue #8152`, `This should not create any lints`, `From issue #11267`, `From issue #14552, but with `#[cfg]`s that are actually `true` in the uitest context`.
- Special coverage signals: unsafe-code coverage.

## Control Flow

`main` drives the primary diagnostic matrix; 3 nested module(s) isolate regression or namespace-sensitive cases; for-loops exercise iterator/range behavior. The file intentionally mixes positive examples with permitted or boundary examples so the lint can distinguish real new without default cases from lookalikes. Diagnostic anchors appear beside the expressions or declarations that should trigger.

## Dependencies

standard/core imports: use std::fmt::Display, use std::marker::PhantomData.

## Integration Points

The file integrates with Clippy compiletest as a UI fixture: crate-level lint attributes enable or suppress lints, `//~` annotations mark expected diagnostics, and ordinary Rust declarations provide the compiler context needed by the lint.

## Risks

diagnostic spans must stay aligned with the `//~` anchors unsafe blocks and raw operations should not be rewritten past semantic boundaries embedded issue/regression comments indicate historically fragile behavior

## Test and Build Signals

Success signal: compiling this 363-line UI fixture under Clippy emits the expected `new_without_default`-related diagnostics at 15 inline marker(s). Allow attributes (3) suppress neighboring lints so this file remains focused on its target behavior. Additional build signals come from unsafe-code coverage.
