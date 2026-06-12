# Research: sources/rust/tests/ui/associated-type-bounds/cant-see-copy-bound-from-child-rigid.rs
## Purpose
This file is a associated type bounds UI test named `cant see copy bound from child rigid`. It exercises diagnostic output, revision-specific behavior using a compact Rust test case rather than production library code.
Source comments/directives give additional context: `We can't see use the `T::Assoc::This: Copy` bound to prove `T::Assoc: Copy``.

## Important APIs/Data Structures
- Traits: `Id`, `Trait`.
- Functions: `foo`, `main`.
- Associated/type aliases: `This`, `Assoc`.

## Control Flow
- `main` is the crate entry point and drives the test by instantiating the relevant types, calling trait methods, or forcing type checking.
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
- Harness directives: `@ revisions: current next`, `@ ignore-compare-mode-next-solver (explicit revisions)`, `@[next] compile-flags: -Znext-solver`.
- Expected inline diagnostics: 1 marker(s), including `~^ ERROR use of moved value`.

