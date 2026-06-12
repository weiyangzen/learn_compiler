# Research: sources/rust/tests/ui/associated-types/hr-associated-type-bound-param-2.rs
## Purpose
This file is a associated types UI test named `hr associated type bound param 2`. It exercises diagnostic output using a compact Rust test case rather than production library code.

## Important APIs/Data Structures
- Traits: `Z`, `bound`, `bound`, `bound`, `bound`, `bound`, `bound`.
- Implementations/projections: `impl Z<'a, u16> for u16`.
- Functions: `h`, `main`.
- Associated/type aliases: `W`, `W`.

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
- Expected inline diagnostics: 7 marker(s), including `~^ ERROR the trait bound `str: Clone` is not satisfied`, `~| ERROR the trait bound `str: Clone` is not satisfied`, `~^ ERROR the trait bound `str: Clone` is not satisfied`, `~| ERROR the trait bound `str: Clone` is not satisfied`, `~| ERROR the trait bound `str: Clone` is not satisfied`, `~^ ERROR the trait bound `str: Clone` and 1 more.

