# Research: sources/rust/tests/ui/associated-consts/type-const-in-array-len-wrong-type.rs
## Purpose
This file is a associated constants UI test named `type const in array len wrong type`. It exercises diagnostic output using a compact Rust test case rather than production library code.

## Important APIs/Data Structures
- ADTs: `OnDiskDirEntry`.
- Implementations/projections: `impl OnDiskDirEntry<'a>`.
- Functions: `lfn_contents`, `main`.
- Associated/type aliases: `const`.
- Constants: `LFN_FRAGMENT_LEN`.

## Control Flow
- `main` is the crate entry point and drives the test by instantiating the relevant types, calling trait methods, or forcing type checking.
- Annotated failing lines intentionally stop normal compilation with expected diagnostics.

## Dependencies
- Requires unstable feature gates: `generic_const_exprs`, `min_generic_const_args`, `inherent_associated_types`.

## Integration Points
- Inline `//~` annotations bind compiler diagnostics to exact source spans.
- The file feeds trait solving, projection normalization, associated item lookup, and diagnostic regression coverage.

## Risks
- Const evaluation and array-length use sites can expose ordering, overflow, or unevaluated-const regressions.
- Diagnostic wording and span placement are part of the test contract and can break the UI baseline even when semantics remain correct.
- Unstable feature gates mean the test may need updates when feature names, gates, or diagnostics evolve.

## Test/Build Signals
- Expected inline diagnostics: 1 marker(s), including `~^ ERROR the constant `2` is not of type `usize``.

