# Research: sources/rust/tests/ui/associated-inherent-types/next-solver-opaque-inherent-fn-ptr-issue-155204.rs
## Purpose
This file is a inherent associated types UI test named `next solver opaque inherent fn ptr issue 155204`. It exercises diagnostic output using a compact Rust test case rather than production library code.
Source comments/directives give additional context: `! Regression test for <https://github.com/rust-lang/rust/issues/155204>`.

## Important APIs/Data Structures
- ADTs: `Windows`.
- Implementations/projections: `impl Windows<fn(&())>`, `impl Trait` in associated types is unstable //~| ERROR unconstrained opaque type fn ret(&self) -> Self::AssocType`.
- Functions: `ret`.
- Associated/type aliases: `parameter`, `parameter`, `AssocType`, `fn`, `annotations`.

## Control Flow
- Top-level functions provide the primary obligations or return types that the compiler must check.
- `impl` blocks connect concrete types to traits or inherent associated items, creating lookup and projection paths.
- Annotated failing lines intentionally stop normal compilation with expected diagnostics.

## Dependencies
- Requires unstable feature gates: `inherent_associated_types`.

## Integration Points
- Inline `//~` annotations bind compiler diagnostics to exact source spans.
- The file feeds trait solving, projection normalization, associated item lookup, and diagnostic regression coverage.

## Risks
- Trait-solver behavior around opaque types, trait objects, or higher-ranked binders is easy to regress with normalization changes.
- Const evaluation and array-length use sites can expose ordering, overflow, or unevaluated-const regressions.
- Diagnostic wording and span placement are part of the test contract and can break the UI baseline even when semantics remain correct.
- Unstable feature gates mean the test may need updates when feature names, gates, or diagnostics evolve.

## Test/Build Signals
- Harness directives: `@compile-flags: -Znext-solver=globally`.
- Expected inline diagnostics: 7 marker(s), including `~^ ERROR type parameter `T` is never used`, `~^ ERROR the type parameter `T` is not constrained by the impl trait, self type, or predicates`, `~^ ERROR `impl Trait` in associated types is unstable`, `~| ERROR unconstrained opaque type`, `~^ ERROR type annotations needed`, `~^ ERROR mismatched types` and 1 more.

