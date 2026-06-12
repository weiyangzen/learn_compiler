# Research: sources/rust/tests/ui/associated-types/defaults-mixed.rs
## Purpose
This file is a associated types UI test named `defaults mixed`. It exercises diagnostic output using a compact Rust test case rather than production library code.
Source comments/directives give additional context: `Tests that a trait with one defaulted and one non-defaulted assoc. type behaves properly.`; ``Bar` must be specified`.

## Important APIs/Data Structures
- Traits: `with`, `Trait`, `items`, `items`.
- Implementations/projections: `impl Trait for ()`, `impl Trait for bool`, `impl Trait for u8`, `impl Trait for u16`.
- Functions: `main`.
- Associated/type aliases: `behaves`, `Foo`, `Bar`, `Foo`, `Bar`, `Foo`, `Bar`.

## Control Flow
- `main` is the crate entry point and drives the test by instantiating the relevant types, calling trait methods, or forcing type checking.
- `impl` blocks connect concrete types to traits or inherent associated items, creating lookup and projection paths.
- Annotated failing lines intentionally stop normal compilation with expected diagnostics.

## Dependencies
- Requires unstable feature gates: `associated_type_defaults`.

## Integration Points
- Inline `//~` annotations bind compiler diagnostics to exact source spans.
- The file feeds trait solving, projection normalization, associated item lookup, and diagnostic regression coverage.

## Risks
- Trait-solver behavior around opaque types, trait objects, or higher-ranked binders is easy to regress with normalization changes.
- Const evaluation and array-length use sites can expose ordering, overflow, or unevaluated-const regressions.
- Diagnostic wording and span placement are part of the test contract and can break the UI baseline even when semantics remain correct.
- Unstable feature gates mean the test may need updates when feature names, gates, or diagnostics evolve.

## Test/Build Signals
- Expected inline diagnostics: 2 marker(s), including `~^ error: not all trait items implemented, missing: `Bar``, `~^ error: not all trait items implemented, missing: `Bar``.

