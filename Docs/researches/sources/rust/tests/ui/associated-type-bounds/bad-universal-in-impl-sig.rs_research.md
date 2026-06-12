# Research: sources/rust/tests/ui/associated-type-bounds/bad-universal-in-impl-sig.rs
## Purpose
This file is a associated type bounds UI test named `bad universal in impl sig`. It exercises diagnostic output using a compact Rust test case rather than production library code.
Source comments/directives give additional context: `It's not possible to insert a universal `impl Trait` here!`.

## Important APIs/Data Structures
- Traits: `Trait`, `Trait2`.
- Implementations/projections: `impl Trait` here! impl dyn Trait<Item: Trait2>`.
- Functions: `main`.
- Associated/type aliases: `Item`, `bounds`.

## Control Flow
- `main` is the crate entry point and drives the test by instantiating the relevant types, calling trait methods, or forcing type checking.
- `impl` blocks connect concrete types to traits or inherent associated items, creating lookup and projection paths.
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
- Expected inline diagnostics: 1 marker(s), including `~^ ERROR associated type bounds are not allowed in `dyn` types`.

