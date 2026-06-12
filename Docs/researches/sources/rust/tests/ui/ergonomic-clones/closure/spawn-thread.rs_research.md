# Research: sources/rust/tests/ui/ergonomic-clones/closure/spawn-thread.rs

## Purpose
`sources/rust/tests/ui/ergonomic-clones/closure/spawn-thread.rs` is a rustc UI-test source focused on the ergonomic_clones feature in async blocks, closures, and dot-use expressions. The file is driven by compiletest directives and embedded source expectations; it has 50 lines and 1115 bytes. Harness outcome directives visible in the source: `[edition2024] check-pass`.

## Important APIs/Data Structures
- Test directives: `revisions: edition2018 edition2024`, `[edition2018] edition: 2018`, `[edition2024] edition: 2024`, `[edition2024] check-pass`.
- Crate attributes: `#![feature(ergonomic_clones)]`, `#![allow(incomplete_features)]`.
- Declared Rust items: `fn foo`, `fn bar`, `fn baz`, `fn main`.
- Item-kind counts: `fn`=4.
- Macro calls visible in the test include `println!`.

## Control Flow
- `main` is the runtime entry point when the test is run; it either executes assertions/constructions or exists only to make the crate complete for a diagnostic scenario.
- No inline `//~` diagnostics are present, so success is checked by compilation or execution rather than matched error text.

## Dependencies
- Imports: `use std::sync::Arc`, `use std::sync::Arc`, `use std::thread`.
- Unstable features enabled or expected: `ergonomic_clones`.

## Integration Points
- Belongs to `tests/ui/ergonomic-clones`, so it integrates with rustc compiletest as a focused regression or behavior check for the ergonomic_clones feature in async blocks, closures, and dot-use expressions.
- `//@` directives are the primary contract with compiletest, controlling revisions, editions, flags, run mode, auxiliary crates, or environment settings.
- It touches closure capture analysis, async lowering, method-call lowering, feature gating, and borrow checking around implicit clone insertion.

## Risks
- Feature gates and compile flags are test inputs; removing or renaming them changes the scenario rather than just the harness metadata.
- Edition and async lowering can affect parsing/capture behavior, so edition directives must stay aligned with the syntax being exercised.

## Test/Build Signals
- Compiletest directives found: `revisions: edition2018 edition2024`, `[edition2018] edition: 2018`, `[edition2024] edition: 2024`, `[edition2024] check-pass`.
- Embedded diagnostic annotations: `0`.
- Contains `fn main`, so a run-pass directive can execute source-level assertions when present.
