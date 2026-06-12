# Research: sources/rust/tests/ui/associated-consts/defaults-not-assumed-fail.rs
## Purpose
This file is a associated constants UI test named `defaults not assumed fail`. It exercises diagnostic output using a compact Rust test case rather than production library code.
Source comments/directives give additional context: `This should not be a constant evaluation error (overflow). The value of`; ``Self::A` must not be assumed to hold inside the trait.`; `An impl that doesn't override any constant will NOT cause a const eval error`; `just because it's defined, but only if the bad constant is used anywhere.`.

## Important APIs/Data Structures
- Traits: `Tr`.
- Implementations/projections: `impl that doesn't override any constant will NOT cause a const eval error // just because it's defined, but only if the bad constant is used a...`, `impl that overrides either constant with a suitable value will be fine. impl Tr for u8`, `impl Tr for u16`, `impl Tr for u32`.
- Functions: `main`.
- Constants: `A`, `B`, `eval`, `A`, `B`, `A`, `B`.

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
- Const evaluation and array-length use sites can expose ordering, overflow, or unevaluated-const regressions.
- Diagnostic wording and span placement are part of the test contract and can break the UI baseline even when semantics remain correct.

## Test/Build Signals
- Harness directives: `@ build-fail`, `@ dont-require-annotations: NOTE`.
- Expected inline diagnostics: 2 marker(s), including `~^ ERROR overflow`, `~^ NOTE constant`.

