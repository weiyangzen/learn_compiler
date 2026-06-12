# Research: sources/rust/tests/ui/associated-types/defaults-in-other-trait-items.rs
## Purpose
This file is a associated types UI test named `defaults in other trait items`. It exercises diagnostic output using a compact Rust test case rather than production library code.
Source comments/directives give additional context: `Associated type defaults may not be assumed inside the trait defining them.`; `i.e. they only resolve to `<Self as Tr>::A`, not the actual type `()``; `An impl that doesn't override the type *can* assume the default.`; `Assoc. consts also cannot assume that default types hold`.

## Important APIs/Data Structures
- Traits: `defining`, `Tr`, `defining`, `AssocConst`, `defining`, `Trait`, `defining`.
- Implementations/projections: `impl that doesn't override the type *can* assume the default. impl Tr for ()`, `impl Tr for u8`, `impl can, however impl AssocConst for ()`.
- Functions: `f`, `f`, `f`, `infer_me_correctly`, `main`.
- Associated/type aliases: `defaults`, `A`, `defaults`, `A`, `Ty`, `defaults`, `Res`, `defaults`.
- Constants: `C`, `C`.

## Control Flow
- `main` is the crate entry point and drives the test by instantiating the relevant types, calling trait methods, or forcing type checking.
- `impl` blocks connect concrete types to traits or inherent associated items, creating lookup and projection paths.
- Annotated failing lines intentionally stop normal compilation with expected diagnostics.

## Dependencies
- Requires unstable feature gates: `associated_type_defaults`.

## Integration Points
- Inline `//~` annotations bind compiler diagnostics to exact source spans.
- The file feeds trait solving, projection normalization, associated item lookup, and diagnostic regression coverage.

## Risks
- Const evaluation and array-length use sites can expose ordering, overflow, or unevaluated-const regressions.
- Diagnostic wording and span placement are part of the test contract and can break the UI baseline even when semantics remain correct.
- Unstable feature gates mean the test may need updates when feature names, gates, or diagnostics evolve.

## Test/Build Signals
- Expected inline diagnostics: 15 marker(s), including `~ NOTE associated type defaults can't be assumed inside the trait defining them`, `~^ ERROR mismatched types`, `~| NOTE expected associated type, found `()``, `~| NOTE expected associated type `<Self as Tr>::A``, `~| NOTE this expression has type `<Self as Tr>::A``, `~ NOTE associated type defaults can't be assumed inside the trait defining them` and 9 more.

