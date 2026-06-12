# Research: sources/rust/tests/ui/associated-types/always-applicable-impls-shadowed-in-trait-def.rs
## Purpose
This file is a associated types UI test named `always applicable impls shadowed in trait def`. It exercises diagnostic output, revision-specific behavior using a compact Rust test case rather than production library code.
Source comments/directives give additional context: `Testing that even if there's an always applicable blanket impl, the trait`; `definition cannot use that impl to normalize its own associated types.`.

## Important APIs/Data Structures
- Traits: `Eq`, `Trait`, `bound`.
- ADTs: `IsEqual`.
- Implementations/projections: `impl to normalize its own associated types. trait Eq<T>`, `impl Eq<T> for T`, `impl Trait for T`.
- Functions: `foo`, `main`.
- Associated/type aliases: `Assoc`, `Assoc`.

## Control Flow
- `main` is the crate entry point and drives the test by instantiating the relevant types, calling trait methods, or forcing type checking.
- `impl` blocks connect concrete types to traits or inherent associated items, creating lookup and projection paths.
- Annotated failing lines intentionally stop normal compilation with expected diagnostics.

## Dependencies
- No nonlocal dependencies are declared beyond the Rust core/std prelude and the UI test harness.

## Integration Points
- The test is compiled in multiple named revisions, so behavior is compared across configuration variants.
- Inline `//~` annotations bind compiler diagnostics to exact source spans.
- The file feeds trait solving, projection normalization, associated item lookup, and diagnostic regression coverage.

## Risks
- Const evaluation and array-length use sites can expose ordering, overflow, or unevaluated-const regressions.
- Diagnostic wording and span placement are part of the test contract and can break the UI baseline even when semantics remain correct.

## Test/Build Signals
- Harness directives: `@ revisions: old next`, `@[next] compile-flags: -Znext-solver`.
- Expected inline diagnostics: 1 marker(s), including `~^ ERROR the trait bound `Self: Eq<<Self as Trait>::Assoc>` is not satisfied`.

