# Research: sources/rust/tests/ui/rust-2021/future-prelude-collision-shadow.rs
## Purpose
This listed file exercises Rust 2021 edition migration, prelude collision, keyword, panic, and reserved-prefix behavior for `future-prelude-collision-shadow`. Source comments summarize the scenario as: Here, `TryIntoU32` is imported but shadowed, but in that case we don't permit its methods to be available.. In compiletest terms, it anchors one or more compiler diagnostics.

## Important APIs/Data Structures
- fn `main`
- Attributes present: `#![warn(rust_2021_prelude_collisions)]`, `#![allow(dead_code)]`, `#![allow(unused_imports)]`.

## Control Flow
- Execution enters `main`, which is the primary runtime or diagnostic trigger for this UI test.

## Dependencies
- Imports: `crate::m::AnotherTrick as TryIntoU32`, `crate::m::*`.

## Integration Points
- Edition selection is an integration point because the same syntax/name can change meaning across editions: `edition:2018`.

## Risks
- Edition-lint expectations are fragile around parser recovery, name-resolution suggestions, and machine-applicability classifications.
- Inline `//~` expectations make wording/span changes visible even when the semantic behavior is unchanged.

## Test/Build Signals
- Compiletest directives observed: `edition:2018`.
- Inline diagnostic expectation markers: 1.
- Crate/item attributes influencing the build: `#![warn(rust_2021_prelude_collisions)]`, `#![allow(dead_code)]`, `#![allow(unused_imports)]`.
- Source size: 32 line(s), 722 byte(s), from the listed file only.
