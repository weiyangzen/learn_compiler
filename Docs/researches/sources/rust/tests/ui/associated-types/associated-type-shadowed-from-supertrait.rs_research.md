# Research: sources/rust/tests/ui/associated-types/associated-type-shadowed-from-supertrait.rs
## Purpose
This file is a associated types UI test named `associated type shadowed from supertrait`. It exercises diagnostic output using a compact Rust test case rather than production library code.
Source comments/directives give additional context: `Test Setting the value of an associated type`; `that is shadowed from a supertrait`.

## Important APIs/Data Structures
- Traits: `Super`, `Sub`.
- Implementations/projections: `impl Clone for Box<dyn Sub<X = T>>`.
- Functions: `clone`, `main`.
- Associated/type aliases: `X`, `X`.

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
- Expected inline diagnostics: 1 marker(s), including `~^ ERROR value of the associated type `X` in `Super` must be specified`.

