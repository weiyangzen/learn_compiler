# Research: sources/rust/tests/ui/associated-types/associated-types-outlives.rs
## Purpose
This file is a associated types UI test named `associated types outlives`. It exercises diagnostic output using a compact Rust test case rather than production library code.
Source comments/directives give additional context: `Regression test for issue #24622. The older associated types code`; `was erroneously assuming that all projections outlived the current`; `fn body, causing this (invalid) code to be accepted.`.

## Important APIs/Data Structures
- Traits: `Foo`.
- Implementations/projections: `impl Foo<'a> for T`.
- Functions: `body`, `denormalise`, `free_and_use`, `main`.
- Associated/type aliases: `Bar`, `Bar`.

## Control Flow
- `main` is the crate entry point and drives the test by instantiating the relevant types, calling trait methods, or forcing type checking.
- Annotated failing lines intentionally stop normal compilation with expected diagnostics.

## Dependencies
- No nonlocal dependencies are declared beyond the Rust core/std prelude and the UI test harness.

## Integration Points
- Inline `//~` annotations bind compiler diagnostics to exact source spans.
- The file feeds trait solving, projection normalization, associated item lookup, and diagnostic regression coverage.

## Risks
- Trait-solver behavior around opaque types, trait objects, or higher-ranked binders is easy to regress with normalization changes.
- Diagnostic wording and span placement are part of the test contract and can break the UI baseline even when semantics remain correct.

## Test/Build Signals
- Expected inline diagnostics: 1 marker(s), including `~ ERROR cannot move out of `x` because it is borrowed`.

