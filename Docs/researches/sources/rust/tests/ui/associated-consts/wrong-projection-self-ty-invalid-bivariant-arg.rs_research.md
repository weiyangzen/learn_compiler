# Research: sources/rust/tests/ui/associated-consts/wrong-projection-self-ty-invalid-bivariant-arg.rs
## Purpose
This file is a associated constants UI test named `wrong projection self ty invalid bivariant arg`. It exercises diagnostic output using a compact Rust test case rather than production library code.

## Important APIs/Data Structures
- ADTs: `Fail`.
- Implementations/projections: `impl Fail<i32>`.
- Functions: `main`.
- Associated/type aliases: `parameter`.
- Constants: `C`.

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
- Expected inline diagnostics: 2 marker(s), including `~^ ERROR: type parameter `T` is never used`, `~^ ERROR no associated function or constant named `C` found for struct `Fail<()>` in the current scope`.

