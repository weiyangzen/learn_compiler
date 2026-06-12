# Research: sources/rust/tests/ui/associated-types/associated-types-project-from-hrtb-in-fn-body.rs
## Purpose
This file is a associated types UI test named `associated types project from hrtb in fn body`. It exercises diagnostic output using a compact Rust test case rather than production library code.
Source comments/directives give additional context: `Check projection of an associated type out of a higher-ranked`; `trait-bound in the context of a function body.`; `x and y here have two distinct lifetimes:`.

## Important APIs/Data Structures
- Traits: `Foo`.
- Functions: `get`, `foo`, `bar`, `main`.
- Associated/type aliases: `out`, `A`.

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
- Expected inline diagnostics: 2 marker(s), including `~^ ERROR lifetime may not live long enough`, `~| ERROR lifetime may not live long enough`.

