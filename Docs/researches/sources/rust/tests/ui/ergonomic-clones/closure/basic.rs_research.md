# Research: sources/rust/tests/ui/ergonomic-clones/closure/basic.rs

## Purpose
`sources/rust/tests/ui/ergonomic-clones/closure/basic.rs` is a rustc UI-test source focused on the ergonomic_clones feature in async blocks, closures, and dot-use expressions. The file is driven by compiletest directives and embedded source expectations; it has 58 lines and 736 bytes. Harness outcome directives visible in the source: `check-pass`.

## Important APIs/Data Structures
- Test directives: `check-pass`.
- Crate attributes: `#![feature(ergonomic_clones)]`, `#![allow(incomplete_features)]`.
- Item attributes include `#[derive(Clone)]`.
- Declared Rust items: `struct Foo`, `impl UseCloned for Foo`, `fn ergonomic_clone_closure_no_captures`, `fn ergonomic_clone_closure_move`, `fn ergonomic_clone_closure_use_cloned`, `fn ergonomic_clone_closure_copy`, `fn main`.
- Item-kind counts: `fn`=5, `impl`=1, `struct`=1.

## Control Flow
- `main` is the runtime entry point when the test is run; it either executes assertions/constructions or exists only to make the crate complete for a diagnostic scenario.
- No inline `//~` diagnostics are present, so success is checked by compilation or execution rather than matched error text.

## Dependencies
- Imports: `use std::clone::UseCloned`, `use std::future::Future`.
- Unstable features enabled or expected: `ergonomic_clones`.

## Integration Points
- Belongs to `tests/ui/ergonomic-clones`, so it integrates with rustc compiletest as a focused regression or behavior check for the ergonomic_clones feature in async blocks, closures, and dot-use expressions.
- `//@` directives are the primary contract with compiletest, controlling revisions, editions, flags, run mode, auxiliary crates, or environment settings.
- It touches closure capture analysis, async lowering, method-call lowering, feature gating, and borrow checking around implicit clone insertion.

## Risks
- Feature gates and compile flags are test inputs; removing or renaming them changes the scenario rather than just the harness metadata.

## Test/Build Signals
- Compiletest directives found: `check-pass`.
- Embedded diagnostic annotations: `0`.
- Contains `fn main`, so a run-pass directive can execute source-level assertions when present.
