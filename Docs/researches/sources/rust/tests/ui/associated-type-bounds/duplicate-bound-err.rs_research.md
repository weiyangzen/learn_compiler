# Research: sources/rust/tests/ui/associated-type-bounds/duplicate-bound-err.rs
## Purpose
This file is a associated type bounds UI test named `duplicate bound err`. It exercises diagnostic output using a compact Rust test case rather than production library code.

## Important APIs/Data Structures
- Traits: `Trait`, `Trait2`, `Trait3`.
- Implementations/projections: `impl Iterator<Item: Copy, Item: Send>`, `impl Iterator<Item: Copy, Item: Copy>`, `impl Iterator<Item: 'static, Item: 'static>`, `impl Iterator<Item: Copy, Item: Send>`, `impl Iterator<Item: Copy, Item: Send>`, `impl Trait for ()` and 6 more.
- Functions: `rpit1`, `rpit2`, `rpit3`, `mismatch`, `mismatch_2`, `foo`, `foo`, `foo`, `uncallable`, `uncallable_const` and 4 more.
- Associated/type aliases: `annotations`, `annotations`, `annotations`, `Tait1`, `type`, `type`, `type`, `type`, `type`, `fn` and 12 more.
- Constants: `ASSOC`, `ASSOC`, `ASSOC`, `ASSOC`.

## Control Flow
- `main` is the crate entry point and drives the test by instantiating the relevant types, calling trait methods, or forcing type checking.
- `impl` blocks connect concrete types to traits or inherent associated items, creating lookup and projection paths.
- Annotated failing lines intentionally stop normal compilation with expected diagnostics.

## Dependencies
- Imports local or standard items through `use` statements: `std::iter`.
- Requires unstable feature gates: `min_generic_const_args`, `type_alias_impl_trait`, `return_type_notation`.

## Integration Points
- Inline `//~` annotations bind compiler diagnostics to exact source spans.
- The file feeds trait solving, projection normalization, associated item lookup, and diagnostic regression coverage.

## Risks
- Trait-solver behavior around opaque types, trait objects, or higher-ranked binders is easy to regress with normalization changes.
- Const evaluation and array-length use sites can expose ordering, overflow, or unevaluated-const regressions.
- Diagnostic wording and span placement are part of the test contract and can break the UI baseline even when semantics remain correct.
- Unstable feature gates mean the test may need updates when feature names, gates, or diagnostics evolve.

## Test/Build Signals
- Harness directives: `@ edition: 2024`.
- Expected inline diagnostics: 25 marker(s), including `~^ ERROR type annotations needed`, `~^ ERROR type annotations needed`, `~^ ERROR type annotations needed`, `~^ ERROR unconstrained opaque type`, `~^ ERROR unconstrained opaque type`, `~^ ERROR unconstrained opaque type` and 19 more.

