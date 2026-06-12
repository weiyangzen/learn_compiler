# Research: sources/rust/tests/ui/ergonomic-clones/closure/immutable-outer-variable.rs

## Purpose
`sources/rust/tests/ui/ergonomic-clones/closure/immutable-outer-variable.rs` is a rustc UI-test source focused on the ergonomic_clones feature in async blocks, closures, and dot-use expressions. The file is driven by compiletest directives and embedded source expectations; it has 16 lines and 322 bytes. The expected behavior is primarily a diagnostic test, using inline `//~` annotations rather than a run-pass assertion.

## Important APIs/Data Structures
- Test directives: `run-rustfix`.
- Crate attributes: `#![feature(ergonomic_clones)]`, `#![allow(incomplete_features)]`.
- Declared Rust items: `fn foo`, `fn main`.
- Item-kind counts: `fn`=2.

## Control Flow
- `main` is the runtime entry point when the test is run; it either executes assertions/constructions or exists only to make the crate complete for a diagnostic scenario.
- Inline diagnostics expected by compiletest: `//~^ ERROR cannot assign to \`y\`, as it is not declared as mutable`.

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

## Test/Build Signals
- Compiletest directives found: `run-rustfix`.
- Embedded diagnostic annotations: `1`.
- Contains `fn main`, so a run-pass directive can execute source-level assertions when present.
