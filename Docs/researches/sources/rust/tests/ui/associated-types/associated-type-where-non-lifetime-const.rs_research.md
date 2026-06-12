# Research: sources/rust/tests/ui/associated-types/associated-type-where-non-lifetime-const.rs
## Purpose
This file is a associated types UI test named `associated type where non lifetime const`. It exercises diagnostic output using a compact Rust test case rather than production library code.
Source comments/directives give additional context: `! regression test for #148627`.

## Important APIs/Data Structures
- Traits: `Trait`.
- Functions: `main`.
- Associated/type aliases: `Assoc2`.
- Constants: `C`.

## Control Flow
- `main` is the crate entry point and drives the test by instantiating the relevant types, calling trait methods, or forcing type checking.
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
- Expected inline diagnostics: 1 marker(s), including `~^ ERROR: only lifetime parameters can be used in this context`.

