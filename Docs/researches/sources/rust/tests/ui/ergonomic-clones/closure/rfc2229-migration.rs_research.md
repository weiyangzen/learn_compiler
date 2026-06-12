# Research: sources/rust/tests/ui/ergonomic-clones/closure/rfc2229-migration.rs

## Purpose
`sources/rust/tests/ui/ergonomic-clones/closure/rfc2229-migration.rs` is a rustc UI-test source focused on the ergonomic_clones feature in async blocks, closures, and dot-use expressions. The file is driven by compiletest directives and embedded source expectations; it has 25 lines and 469 bytes. Harness outcome directives visible in the source: `check-pass`.

## Important APIs/Data Structures
- Test directives: `run-rustfix`, `edition:2018`, `check-pass`.
- Crate attributes: `#![feature(ergonomic_clones)]`, `#![warn(rust_2021_compatibility)]`, `#![allow(incomplete_features)]`.
- Item attributes include `#[derive(Debug)]`.
- Declared Rust items: `struct Foo`, `impl Drop for Foo`, `fn drop`, `fn main`.
- Item-kind counts: `fn`=2, `impl`=1, `struct`=1.
- Macro calls visible in the test include `println!`.

## Control Flow
- `main` is the runtime entry point when the test is run; it either executes assertions/constructions or exists only to make the crate complete for a diagnostic scenario.
- Inline diagnostics expected by compiletest: `//~^ HELP: add a dummy`; `//~| WARNING: drop order`.

## Dependencies
- Unstable features enabled or expected: `ergonomic_clones`.

## Integration Points
- Belongs to `tests/ui/ergonomic-clones`, so it integrates with rustc compiletest as a focused regression or behavior check for the ergonomic_clones feature in async blocks, closures, and dot-use expressions.
- `//@` directives are the primary contract with compiletest, controlling revisions, editions, flags, run mode, auxiliary crates, or environment settings.
- Inline `//~` annotations bind compiler diagnostics to exact source spans and message fragments, making this file sensitive to diagnostic wording and recovery changes.
- It touches closure capture analysis, async lowering, method-call lowering, feature gating, and borrow checking around implicit clone insertion.

## Risks
- Diagnostic wording, labels, or recovery spans are part of the contract; compiler refactors can require deliberate expectation updates.
- Feature gates and compile flags are test inputs; removing or renaming them changes the scenario rather than just the harness metadata.
- Edition and async lowering can affect parsing/capture behavior, so edition directives must stay aligned with the syntax being exercised.

## Test/Build Signals
- Compiletest directives found: `run-rustfix`, `edition:2018`, `check-pass`.
- Embedded diagnostic annotations: `2`.
- Contains `fn main`, so a run-pass directive can execute source-level assertions when present.
