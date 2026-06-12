# Research: sources/rust/tests/ui/rust-2018/remove-extern-crate.rs
## Purpose
This listed file exercises Rust 2018 edition migration, keyword, path, extern crate, and lint behavior for `remove-extern-crate`. Source comments summarize the scenario as: Shouldn't suggest changing to `use`, as `another_name` would no longer be added to the prelude which could cause compilation errors for imports that use `another_name` in other. In compiletest terms, it is expected to type-check/compile without diagnostics; it anchors one or more compiler diagnostics.

## Important APIs/Data Structures
- fn `main`
- Attributes present: `#![warn(rust_2018_idioms)]`, `#![allow(dropping_copy_types)]`, `#![allow(unused_imports)]`, `#[macro_use]`.

## Control Flow
- Execution enters `main`, which is the primary runtime or diagnostic trigger for this UI test.

## Dependencies
- Imports: `remove_extern_crate`.
- Extern crates: `core`, `core as another_name`, `remove_extern_crate as something_else`, `alloc`.

## Integration Points
- Compiletest integration directives connect this file to auxiliary crates or special build modes: `aux-build:remove-extern-crate.rs`, `compile-flags:--extern remove_extern_crate`.
- Edition selection is an integration point because the same syntax/name can change meaning across editions: `edition:2018`.
- Compiler flags or environment directives are part of the contract: `compile-flags:--extern remove_extern_crate`.

## Risks
- Edition-lint expectations are fragile around parser recovery, name-resolution suggestions, and machine-applicability classifications.
- Inline `//~` expectations make wording/span changes visible even when the semantic behavior is unchanged.

## Test/Build Signals
- Compiletest directives observed: `run-rustfix`, `edition:2018`, `check-pass`, `aux-build:remove-extern-crate.rs`, `compile-flags:--extern remove_extern_crate`.
- Inline diagnostic expectation markers: 3.
- Crate/item attributes influencing the build: `#![warn(rust_2018_idioms)]`, `#![allow(dropping_copy_types)]`, `#![allow(unused_imports)]`, `#[macro_use]`.
- Source size: 51 line(s), 1283 byte(s), from the listed file only.
