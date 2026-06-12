# Research: sources/rust/tests/ui/associated-inherent-types/bound_vars_in_args.rs
## Purpose
This file is a inherent associated types UI test named `bound vars in args`. It exercises diagnostic output using a compact Rust test case rather than production library code.
Source comments/directives give additional context: `Test whether we can resolve to the right IAT when the self type`; `contains a bound type. This should ideally use the second impl.`.

## Important APIs/Data Structures
- ADTs: `Foo`, `Bar`.
- Implementations/projections: `impl Foo<[u8]>`, `impl Foo<T>`.
- Functions: `main`.
- Associated/type aliases: `IAT`, `IAT`.

## Control Flow
- `main` is the crate entry point and drives the test by instantiating the relevant types, calling trait methods, or forcing type checking.
- `impl` blocks connect concrete types to traits or inherent associated items, creating lookup and projection paths.
- Annotated failing lines intentionally stop normal compilation with expected diagnostics.

## Dependencies
- Requires unstable feature gates: `non_lifetime_binders`, `inherent_associated_types`.

## Integration Points
- Inline `//~` annotations bind compiler diagnostics to exact source spans.
- The file feeds trait solving, projection normalization, associated item lookup, and diagnostic regression coverage.

## Risks
- Trait-solver behavior around opaque types, trait objects, or higher-ranked binders is easy to regress with normalization changes.
- Const evaluation and array-length use sites can expose ordering, overflow, or unevaluated-const regressions.
- Diagnostic wording and span placement are part of the test contract and can break the UI baseline even when semantics remain correct.
- Unstable feature gates mean the test may need updates when feature names, gates, or diagnostics evolve.

## Test/Build Signals
- Expected inline diagnostics: 1 marker(s), including `~^ ERROR: multiple applicable items in scope`.

