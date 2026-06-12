# Research: sources/rust/tests/ui/rust-2018/uniform-paths/from-decl-macro.rs
## Purpose
This listed file exercises Rust 2018 uniform path resolution and name ambiguity diagnostics for `from-decl-macro`. In compiletest terms, it is expected to type-check/compile without diagnostics.

## Important APIs/Data Structures
- fn `main`
- Attributes present: `#![feature(decl_macro)]`.

## Control Flow
- Execution enters `main`, which is the primary runtime or diagnostic trigger for this UI test.
- Macro expansion is part of the control path; name resolution or diagnostics may occur after expansion rather than directly at the written call site.

## Dependencies
- No explicit imports or extern crates are visible; dependencies are primarily the language prelude, compiletest harness, and rustc diagnostics.

## Integration Points
- Edition selection is an integration point because the same syntax/name can change meaning across editions: `edition:2018`.

## Risks
- Edition-lint expectations are fragile around parser recovery, name-resolution suggestions, and machine-applicability classifications.

## Test/Build Signals
- Compiletest directives observed: `build-pass (FIXME(62277): could be check-pass?)`, `edition:2018`.
- Inline diagnostic expectation markers: 0.
- Crate/item attributes influencing the build: `#![feature(decl_macro)]`.
- Source size: 12 line(s), 175 byte(s), from the listed file only.
