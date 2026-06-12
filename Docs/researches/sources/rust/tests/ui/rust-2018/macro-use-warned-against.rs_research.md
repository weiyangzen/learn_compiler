# Research: sources/rust/tests/ui/rust-2018/macro-use-warned-against.rs
## Purpose
This listed file exercises Rust 2018 edition migration, keyword, path, extern crate, and lint behavior for `macro-use-warned-against`. In compiletest terms, it is expected to type-check/compile without diagnostics; it anchors one or more compiler diagnostics.

## Important APIs/Data Structures
- fn `main`
- Attributes present: `#![warn(macro_use_extern_crate, unused)]`, `#[macro_use] //~ WARN applying the `#[macro_use]`, `#[macro_use] //~ WARN unused `#[macro_use]`.

## Control Flow
- Execution enters `main`, which is the primary runtime or diagnostic trigger for this UI test.
- Macro expansion is part of the control path; name resolution or diagnostics may occur after expansion rather than directly at the written call site.

## Dependencies
- Extern crates: `macro_use_warned_against`, `macro_use_warned_against2`.

## Integration Points
- Compiletest integration directives connect this file to auxiliary crates or special build modes: `aux-build:macro-use-warned-against.rs`, `aux-build:macro-use-warned-against2.rs`.

## Risks
- Edition-lint expectations are fragile around parser recovery, name-resolution suggestions, and machine-applicability classifications.
- Inline `//~` expectations make wording/span changes visible even when the semantic behavior is unchanged.

## Test/Build Signals
- Compiletest directives observed: `aux-build:macro-use-warned-against.rs`, `aux-build:macro-use-warned-against2.rs`, `check-pass`.
- Inline diagnostic expectation markers: 2.
- Crate/item attributes influencing the build: `#![warn(macro_use_extern_crate, unused)]`, `#[macro_use] //~ WARN applying the `#[macro_use]`, `#[macro_use] //~ WARN unused `#[macro_use]`.
- Source size: 14 line(s), 393 byte(s), from the listed file only.
