# Research: sources/rust/tests/ui/associated-types/associated-type-call.rs
## Purpose
This file is a associated types UI test named `associated type call`. It exercises diagnostic output using a compact Rust test case rather than production library code.
Source comments/directives give additional context: `issue: <https://github.com/rust-lang/rust/issues/142473>`.

## Important APIs/Data Structures
- Traits: `Trait`.
- ADTs: `T`.
- Implementations/projections: `impl Trait for ()`.
- Functions: `f`, `f`, `main`.
- Associated/type aliases: `Assoc`, `Assoc`.

## Control Flow
- `main` is the crate entry point and drives the test by instantiating the relevant types, calling trait methods, or forcing type checking.
- `impl` blocks connect concrete types to traits or inherent associated items, creating lookup and projection paths.
- Annotated failing lines intentionally stop normal compilation with expected diagnostics.

## Dependencies
- No nonlocal dependencies are declared beyond the Rust core/std prelude and the UI test harness.

## Integration Points
- Inline `//~` annotations bind compiler diagnostics to exact source spans.
- The file feeds trait solving, projection normalization, associated item lookup, and diagnostic regression coverage.

## Risks
- Trait-solver behavior around opaque types, trait objects, or higher-ranked binders is easy to regress with normalization changes.
- Const evaluation and array-length use sites can expose ordering, overflow, or unevaluated-const regressions.
- Diagnostic wording and span placement are part of the test contract and can break the UI baseline even when semantics remain correct.

## Test/Build Signals
- Harness directives: `@ run-rustfix`.
- Expected inline diagnostics: 1 marker(s), including `~^ ERROR no associated function or constant named `Assoc` found for unit type `()` in the current scope`.

