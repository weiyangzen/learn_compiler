# Research: sources/rust/tests/ui/associated-type-bounds/return-type-notation/non-rpitit.rs
## Purpose
This file is a associated type bounds UI test named `non rpitit`. It exercises diagnostic output using a compact Rust test case rather than production library code.

## Important APIs/Data Structures
- Traits: `Trait`.
- Implementations/projections: `impl Trait` fn path<T>() where T: Trait, T::method(..): Send`, `impl Trait` fn main()`.
- Functions: `method`, `bound`, `path`, `main`.
- Associated/type aliases: `notation`, `notation`.

## Control Flow
- `main` is the crate entry point and drives the test by instantiating the relevant types, calling trait methods, or forcing type checking.
- `impl` blocks connect concrete types to traits or inherent associated items, creating lookup and projection paths.
- Annotated failing lines intentionally stop normal compilation with expected diagnostics.

## Dependencies
- Requires unstable feature gates: `return_type_notation`.

## Integration Points
- Inline `//~` annotations bind compiler diagnostics to exact source spans.
- The file feeds trait solving, projection normalization, associated item lookup, and diagnostic regression coverage.

## Risks
- Trait-solver behavior around opaque types, trait objects, or higher-ranked binders is easy to regress with normalization changes.
- Diagnostic wording and span placement are part of the test contract and can break the UI baseline even when semantics remain correct.
- Unstable feature gates mean the test may need updates when feature names, gates, or diagnostics evolve.

## Test/Build Signals
- Expected inline diagnostics: 2 marker(s), including `~^ ERROR return type notation used on function that is not `async` and does not return `impl Trait``, `~^ ERROR return type notation used on function that is not `async` and does not return `impl Trait``.

