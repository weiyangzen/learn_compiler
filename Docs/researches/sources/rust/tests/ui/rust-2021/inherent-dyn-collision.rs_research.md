# Research: sources/rust/tests/ui/rust-2021/inherent-dyn-collision.rs
## Purpose
This listed file exercises Rust 2021 edition migration, prelude collision, keyword, panic, and reserved-prefix behavior for `inherent-dyn-collision`. Source comments summarize the scenario as: Test case where the method we want is an inherent method on a dyn Trait. In that case, the fix is to insert `*` on the receiver.. In compiletest terms, it is expected to type-check/compile without diagnostics; it anchors one or more compiler diagnostics.

## Important APIs/Data Structures
- trait `TryIntoU32`
- impl block
- fn `get_dyn_trait`
- fn `main`
- Attributes present: `#![warn(rust_2021_prelude_collisions)]`, `#[allow(dead_code)]`.

## Control Flow
- Execution enters `main`, which is the primary runtime or diagnostic trigger for this UI test.

## Dependencies
- Imports: `super::get_dyn_trait`.

## Integration Points
- Edition selection is an integration point because the same syntax/name can change meaning across editions: `edition:2018`.

## Risks
- Edition-lint expectations are fragile around parser recovery, name-resolution suggestions, and machine-applicability classifications.
- Inline `//~` expectations make wording/span changes visible even when the semantic behavior is unchanged.

## Test/Build Signals
- Compiletest directives observed: `check-pass`, `run-rustfix`, `edition:2018`.
- Inline diagnostic expectation markers: 2.
- Crate/item attributes influencing the build: `#![warn(rust_2021_prelude_collisions)]`, `#[allow(dead_code)]`.
- Source size: 54 line(s), 1500 byte(s), from the listed file only.
