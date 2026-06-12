# Research: sources/rust/tests/ui/associated-types/associated-types-coherence-failure.rs
## Purpose
This file is a associated types UI test named `associated types coherence failure`. It exercises diagnostic output using a compact Rust test case rather than production library code.
Source comments/directives give additional context: `Test that coherence detects overlap when some of the types in the`; `impls are projections of associated type. Issue #20624.`; `Trait for moving into a `Cow``; `Moves `self` into `Cow``.

## Important APIs/Data Structures
- Traits: `IntoCow`, `ToOwned`.
- ADTs: `Cow`.
- Implementations/projections: `impl IntoCow<'a, B> for <B as ToOwned>::Owned where B: ToOwned`, `impl IntoCow<'a, B> for Cow<'a, B> where B: ToOwned`, `impl IntoCow<'a, B> for &'a B where B: ToOwned`, `impl ToOwned for u8`.
- Functions: `into_cow`, `into_cow`, `into_cow`, `into_cow`, `to_owned`, `to_owned`, `main`.
- Associated/type aliases: `Owned`, `Owned`.
- Statics: `u8`, `u8`.

## Control Flow
- `main` is the crate entry point and drives the test by instantiating the relevant types, calling trait methods, or forcing type checking.
- `impl` blocks connect concrete types to traits or inherent associated items, creating lookup and projection paths.
- Annotated failing lines intentionally stop normal compilation with expected diagnostics.

## Dependencies
- Imports local or standard items through `use` statements: `std::marker::PhantomData`, `std::ops::Deref`.

## Integration Points
- Inline `//~` annotations bind compiler diagnostics to exact source spans.
- The file feeds trait solving, projection normalization, associated item lookup, and diagnostic regression coverage.

## Risks
- Diagnostic wording and span placement are part of the test contract and can break the UI baseline even when semantics remain correct.

## Test/Build Signals
- Expected inline diagnostics: 2 marker(s), including `~^ ERROR E0119`, `~^ ERROR E0119`.

