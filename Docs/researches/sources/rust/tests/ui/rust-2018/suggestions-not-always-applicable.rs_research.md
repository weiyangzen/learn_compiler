# Research: sources/rust/tests/ui/rust-2018/suggestions-not-always-applicable.rs
## Purpose
This listed file exercises Rust 2018 edition migration, keyword, path, extern crate, and lint behavior for `suggestions-not-always-applicable`. In compiletest terms, it is expected to type-check/compile without diagnostics.

## Important APIs/Data Structures
- struct `Foo`
- fn `main`
- Attributes present: `#![warn(rust_2018_compatibility)]`, `#[foo]`.

## Control Flow
- Execution enters `main`, which is the primary runtime or diagnostic trigger for this UI test.
- Macro expansion is part of the control path; name resolution or diagnostics may occur after expansion rather than directly at the written call site.

## Dependencies
- Imports: `crate::foo::foo`.
- Extern crates: `suggestions_not_always_applicable as foo`.

## Integration Points
- Edition selection is an integration point because the same syntax/name can change meaning across editions: `edition:2015`.
- Target filters and needs directives constrain where the harness should run this test.

## Risks
- Edition-lint expectations are fragile around parser recovery, name-resolution suggestions, and machine-applicability classifications.

## Test/Build Signals
- Compiletest directives observed: `proc-macro: suggestions-not-always-applicable.rs`, `edition:2015`, `run-rustfix`, `rustfix-only-machine-applicable`, `check-pass`, `ignore-backends: gcc`.
- Inline diagnostic expectation markers: 0.
- Crate/item attributes influencing the build: `#![warn(rust_2018_compatibility)]`, `#[foo]`.
- Source size: 23 line(s), 370 byte(s), from the listed file only.
