# Research: sources/rust/tests/ui/associated-types/associated-types-projection-from-known-type-in-impl.rs
## Purpose
This file is a associated types UI test named `associated types projection from known type in impl`. It exercises successful compilation/execution, diagnostic output using a compact Rust test case rather than production library code.
Source comments/directives give additional context: `Test where the impl self type uses a projection from a constant type.`.

## Important APIs/Data Structures
- Traits: `Int`, `NonZero`.
- Implementations/projections: `impl self type uses a projection from a constant type. trait Int`, `impl Int for i32`, `impl Int for i64`, `impl Int for u32`, `impl Int for u64`, `impl NonZero for <i32 as Int>::T` and 3 more.
- Functions: `dummy`, `non_zero`, `non_zero`, `non_zero`, `non_zero`, `non_zero`, `main`.
- Associated/type aliases: `uses`, `T`, `T`, `T`, `T`, `T`.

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
- Expected inline diagnostics: 1 marker(s), including `~ WARN method `dummy` is never used`.

