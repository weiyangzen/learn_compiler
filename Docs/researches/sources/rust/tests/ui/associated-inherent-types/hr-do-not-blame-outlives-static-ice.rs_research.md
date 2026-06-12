# Research: sources/rust/tests/ui/associated-inherent-types/hr-do-not-blame-outlives-static-ice.rs
## Purpose
This file is a inherent associated types UI test named `hr do not blame outlives static ice`. It exercises diagnostic output using a compact Rust test case rather than production library code.
Source comments/directives give additional context: `Regression test for #146467.`.

## Important APIs/Data Structures
- Traits: `type`.
- ADTs: `Foo`.
- Implementations/projections: `impl Foo<fn(&())>`.
- Functions: `foo`, `main`.
- Associated/type aliases: `Assoc`.

## Control Flow
- `main` is the crate entry point and drives the test by instantiating the relevant types, calling trait methods, or forcing type checking.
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
- Harness directives: `@ compile-flags: -Zdeduplicate-diagnostics=yes`.
- Expected inline diagnostics: 3 marker(s), including `~^ ERROR the lifetime parameter `'a` is not constrained by the impl trait`, `~^ ERROR mismatched types`, `~| ERROR higher-ranked subtype error`.

