# Research: sources/rust/tests/ui/associated-consts/associated-const-type-parameters.rs
## Purpose
This file is a associated constants UI test named `associated const type parameters`. It exercises successful compilation/execution, diagnostic output using a compact Rust test case rather than production library code.

## Important APIs/Data Structures
- Traits: `Foo`, `Bar`.
- ADTs: `Abc`, `Def`, `Proxy`.
- Implementations/projections: `impl Foo for Abc`, `impl Foo for Def`, `impl Foo for Proxy<T>`.
- Functions: `get_x`, `sub`, `main`.
- Constants: `X`, `X`, `X`, `X`, `Y`.

## Control Flow
- `main` is the crate entry point and drives the test by instantiating the relevant types, calling trait methods, or forcing type checking.
- `impl` blocks connect concrete types to traits or inherent associated items, creating lookup and projection paths.
- Annotated failing lines intentionally stop normal compilation with expected diagnostics.

## Dependencies
- No nonlocal dependencies are declared beyond the Rust core/std prelude and the UI test harness.

## Integration Points
- The source participates in run-pass execution after compilation.
- Inline `//~` annotations bind compiler diagnostics to exact source spans.
- The file feeds trait solving, projection normalization, associated item lookup, and diagnostic regression coverage.

## Risks
- Const evaluation and array-length use sites can expose ordering, overflow, or unevaluated-const regressions.
- Diagnostic wording and span placement are part of the test contract and can break the UI baseline even when semantics remain correct.

## Test/Build Signals
- Harness directives: `@ run-pass`.
- Expected inline diagnostics: 1 marker(s), including `~ WARN trait `Bar` is never used`.

