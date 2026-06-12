# Research: sources/rust/tests/ui/associated-type-bounds/inside-adt.rs
## Purpose
This file is a associated type bounds UI test named `inside adt`. It exercises diagnostic output using a compact Rust test case rather than production library code.

## Important APIs/Data Structures
- ADTs: `S1`, `S2`, `S3`, `E1`, `E2`, `E3`, `U1`, `U2`, `U3`.
- Functions: `main`.
- Associated/type aliases: `bounds`, `bounds`, `bounds`, `bounds`, `bounds`, `bounds`, `bounds`, `bounds`, `bounds`.

## Control Flow
- `main` is the crate entry point and drives the test by instantiating the relevant types, calling trait methods, or forcing type checking.
- Annotated failing lines intentionally stop normal compilation with expected diagnostics.

## Dependencies
- Imports local or standard items through `use` statements: `std::mem::ManuallyDrop`.

## Integration Points
- Inline `//~` annotations bind compiler diagnostics to exact source spans.
- The file feeds trait solving, projection normalization, associated item lookup, and diagnostic regression coverage.

## Risks
- Trait-solver behavior around opaque types, trait objects, or higher-ranked binders is easy to regress with normalization changes.
- Diagnostic wording and span placement are part of the test contract and can break the UI baseline even when semantics remain correct.

## Test/Build Signals
- Expected inline diagnostics: 9 marker(s), including `~^ ERROR associated type bounds are not allowed in `dyn` types`, `~^ ERROR associated type bounds are not allowed in `dyn` types`, `~^ ERROR associated type bounds are not allowed in `dyn` types`, `~^ ERROR associated type bounds are not allowed in `dyn` types`, `~^ ERROR associated type bounds are not allowed in `dyn` types`, `~^ ERROR associated type bounds are not allowed in `dyn` types` and 3 more.

