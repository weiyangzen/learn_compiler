# Research: sources/rust/tests/ui/associated-type-bounds/return-type-notation/bad-inputs-and-output.rs
## Purpose
This file is a associated type bounds UI test named `bad inputs and output`. It exercises diagnostic output using a compact Rust test case rather than production library code.

## Important APIs/Data Structures
- Traits: `Trait`.
- Functions: `method`, `foo`, `bar`, `baz`, `foo_path`, `bar_path`, `bay_path`, `baz_path`, `foo_qualified`, `bar_qualified` and 2 more.
- Associated/type aliases: `notation`, `not`, `notation`, `notation`, `notation`, `not`, `notation`, `not`, `notation`, `notation` and 3 more.

## Control Flow
- `main` is the crate entry point and drives the test by instantiating the relevant types, calling trait methods, or forcing type checking.
- Annotated failing lines intentionally stop normal compilation with expected diagnostics.

## Dependencies
- Requires unstable feature gates: `return_type_notation`.

## Integration Points
- Inline `//~` annotations bind compiler diagnostics to exact source spans.
- The file feeds trait solving, projection normalization, associated item lookup, and diagnostic regression coverage.

## Risks
- Diagnostic wording and span placement are part of the test contract and can break the UI baseline even when semantics remain correct.
- Unstable feature gates mean the test may need updates when feature names, gates, or diagnostics evolve.

## Test/Build Signals
- Harness directives: `@ edition: 2021`, `@ run-rustfix`.
- Expected inline diagnostics: 10 marker(s), including `~^ ERROR argument types not allowed with return type notation`, `~^ ERROR return type not allowed with return type notation`, `~^ ERROR return type notation arguments must be elided with `..``, `~^ ERROR argument types not allowed with return type notation`, `~^ ERROR return type not allowed with return type notation`, `~^ ERROR return type not allowed with return type notation` and 4 more.

