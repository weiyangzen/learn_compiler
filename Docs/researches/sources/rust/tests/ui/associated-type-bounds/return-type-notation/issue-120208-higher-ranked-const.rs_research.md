# Research: sources/rust/tests/ui/associated-type-bounds/return-type-notation/issue-120208-higher-ranked-const.rs
## Purpose
This file is a associated type bounds UI test named `issue 120208 higher ranked const`. It exercises diagnostic output using a compact Rust test case rather than production library code.

## Important APIs/Data Structures
- Traits: `HealthCheck`.
- Functions: `check`, `do_health_check_par`, `main`.
- Associated/type aliases: `notation`.
- Constants: `N`, `parameters`.

## Control Flow
- `main` is the crate entry point and drives the test by instantiating the relevant types, calling trait methods, or forcing type checking.
- Annotated failing lines intentionally stop normal compilation with expected diagnostics.

## Dependencies
- Requires unstable feature gates: `return_type_notation`.

## Integration Points
- Inline `//~` annotations bind compiler diagnostics to exact source spans.
- The file feeds trait solving, projection normalization, associated item lookup, and diagnostic regression coverage.

## Risks
- Const evaluation and array-length use sites can expose ordering, overflow, or unevaluated-const regressions.
- Diagnostic wording and span placement are part of the test contract and can break the UI baseline even when semantics remain correct.
- Unstable feature gates mean the test may need updates when feature names, gates, or diagnostics evolve.

## Test/Build Signals
- Harness directives: `@ edition: 2021`.
- Expected inline diagnostics: 1 marker(s), including `~^ ERROR return type notation is not allowed for functions that have const parameters`.

