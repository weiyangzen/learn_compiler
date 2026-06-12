# Research: sources/rust/tests/ui/associated-type-bounds/cant-see-copy-bound-from-child-rigid-2.rs
## Purpose
This file is a associated type bounds UI test named `cant see copy bound from child rigid 2`. It exercises diagnostic output using a compact Rust test case rather than production library code.
Source comments/directives give additional context: `We can't see use the `T::Assoc::This: Copy` bound to prove `T::Assoc: Copy``.

## Important APIs/Data Structures
- Traits: `Id`, `Trait`.
- Implementations/projections: `impl Id for T`.
- Functions: `foo`, `main`.
- Associated/type aliases: `This`, `This`, `Assoc`.

## Control Flow
- `main` is the crate entry point and drives the test by instantiating the relevant types, calling trait methods, or forcing type checking.
- Annotated failing lines intentionally stop normal compilation with expected diagnostics.

## Dependencies
- No nonlocal dependencies are declared beyond the Rust core/std prelude and the UI test harness.

## Integration Points
- Inline `//~` annotations bind compiler diagnostics to exact source spans.
- The file feeds trait solving, projection normalization, associated item lookup, and diagnostic regression coverage.

## Risks
- Diagnostic wording and span placement are part of the test contract and can break the UI baseline even when semantics remain correct.

## Test/Build Signals
- Expected inline diagnostics: 1 marker(s), including `~^ ERROR use of moved value`.

