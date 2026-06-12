# Research: sources/rust/tests/ui/associated-inherent-types/impl_params_are_infers.rs
## Purpose
This file is a inherent associated types UI test named `impl params are infers`. It exercises diagnostic output using a compact Rust test case rather than production library code.
Source comments/directives give additional context: `Test whether IAT resolution in item signatures will actually instantiate the`; `impl's params with infers before equating self types, or if we "cheat" and`; `use a heuristic (e.g. DeepRejectCtxt).`; `It would be illegal to resolve to `Foo<T, T, u8>::IAT` as `T` and `U` are`.

## Important APIs/Data Structures
- Traits: `Identity`.
- ADTs: `Foo`, `Bar`.
- Implementations/projections: `impl Foo<T, T, u8>`, `impl Foo<T, U, u16>`, `impl Identity for T`.
- Functions: `main`.
- Associated/type aliases: `IAT`, `IAT`, `This`, `This`.

## Control Flow
- `main` is the crate entry point and drives the test by instantiating the relevant types, calling trait methods, or forcing type checking.
- Annotated failing lines intentionally stop normal compilation with expected diagnostics.

## Dependencies
- Requires unstable feature gates: `inherent_associated_types`.

## Integration Points
- Inline `//~` annotations bind compiler diagnostics to exact source spans.
- The file feeds trait solving, projection normalization, associated item lookup, and diagnostic regression coverage.

## Risks
- Const evaluation and array-length use sites can expose ordering, overflow, or unevaluated-const regressions.
- Diagnostic wording and span placement are part of the test contract and can break the UI baseline even when semantics remain correct.
- Unstable feature gates mean the test may need updates when feature names, gates, or diagnostics evolve.

## Test/Build Signals
- Expected inline diagnostics: 1 marker(s), including `~^ ERROR: multiple applicable items in scope`.

