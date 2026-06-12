# Research: sources/rust/tests/ui/rust-2018/future-proofing-locals.rs
## Purpose
This listed file exercises Rust 2018 edition migration, keyword, path, extern crate, and lint behavior for `future-proofing-locals`. In compiletest terms, it anchors one or more compiler diagnostics.

## Important APIs/Data Structures
- fn `type_param`
- fn `self_import`
- fn `let_binding`
- fn `param_binding`
- fn `match_binding`
- fn `nested`
- fn `main`
- Attributes present: `#![allow(non_camel_case_types)]`, `#![allow(unused_imports)]`.

## Control Flow
- Execution enters `main`, which is the primary runtime or diagnostic trigger for this UI test.

## Dependencies
- Imports: `T as _`, `T::U`, `T::*`, `T`, `x as _`, `x::y`, `x::*`, `x`, `{T as _, x}`.

## Integration Points
- Edition selection is an integration point because the same syntax/name can change meaning across editions: `edition:2018`.

## Risks
- Edition-lint expectations are fragile around parser recovery, name-resolution suggestions, and machine-applicability classifications.
- Inline `//~` expectations make wording/span changes visible even when the semantic behavior is unchanged.

## Test/Build Signals
- Compiletest directives observed: `edition:2018`.
- Inline diagnostic expectation markers: 9.
- Crate/item attributes influencing the build: `#![allow(non_camel_case_types)]`, `#![allow(unused_imports)]`.
- Source size: 50 line(s), 1004 byte(s), from the listed file only.
