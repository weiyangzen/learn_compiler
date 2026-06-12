# Research: sources/rust/tests/ui/associated-type-bounds/assoc-type-eq-with-dyn-atb-fail.rs
## Purpose
This file is a associated type bounds UI test named `assoc type eq with dyn atb fail`. It exercises diagnostic output using a compact Rust test case rather than production library code.
Source comments/directives give additional context: `This test documents that `type Out = Box<dyn Bar<Assoc: Copy>>;``; `is allowed and will correctly reject an opaque `type Out` which`; `does not satisfy the bound `<TheType as Bar>::Assoc: Copy`.`; `FIXME(rust-lang/lang): I think this behavior is logical if we want to allow`.

## Important APIs/Data Structures
- Traits: `Bar`, `Thing`.
- ADTs: `AssocNoCopy`.
- Implementations/projections: `impl Bar for AssocNoCopy`, `impl Thing for AssocNoCopy`.
- Functions: `main`, `func`, `func`.
- Associated/type aliases: `Out`, `Out`, `Assoc`, `Out`, `Assoc`, `Out`, `bounds`.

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

