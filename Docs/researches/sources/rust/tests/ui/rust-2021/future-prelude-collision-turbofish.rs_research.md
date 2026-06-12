# Research: sources/rust/tests/ui/rust-2021/future-prelude-collision-turbofish.rs
## Purpose
This listed file exercises Rust 2021 edition migration, prelude collision, keyword, panic, and reserved-prefix behavior for `future-prelude-collision-turbofish`. Source comments summarize the scenario as: See https://github.com/rust-lang/rust/issues/88442. In compiletest terms, it is expected to type-check/compile without diagnostics; it anchors one or more compiler diagnostics.

## Important APIs/Data Structures
- trait `AnnotatableTryInto`
- fn `main`
- Attributes present: `#![allow(unused)]`, `#![warn(rust_2021_prelude_collisions)]`.

## Control Flow
- Execution enters `main`, which is the primary runtime or diagnostic trigger for this UI test.

## Dependencies
- No explicit imports or extern crates are visible; dependencies are primarily the language prelude, compiletest harness, and rustc diagnostics.

## Integration Points
- Edition selection is an integration point because the same syntax/name can change meaning across editions: `edition:2018`.

## Risks
- Edition-lint expectations are fragile around parser recovery, name-resolution suggestions, and machine-applicability classifications.
- Inline `//~` expectations make wording/span changes visible even when the semantic behavior is unchanged.

## Test/Build Signals
- Compiletest directives observed: `run-rustfix`, `edition:2018`, `check-pass`.
- Inline diagnostic expectation markers: 4.
- Crate/item attributes influencing the build: `#![allow(unused)]`, `#![warn(rust_2021_prelude_collisions)]`.
- Source size: 28 line(s), 925 byte(s), from the listed file only.
