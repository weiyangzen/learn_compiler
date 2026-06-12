# Research: sources/rust/tests/ui/associated-type-bounds/return-type-notation/not-a-method.rs
## Purpose
This file is a associated type bounds UI test named `not a method`. It exercises diagnostic output using a compact Rust test case rather than production library code.
Source comments/directives give additional context: `Forgot the `T::``; `Forgot the `T::`, AND typoed `(..)` to `()``.

## Important APIs/Data Structures
- Traits: `Tr`.
- Functions: `function`, `not_a_method`, `not_a_method_and_typoed`, `method`, `maybe_method_overlaps`, `maybe_method_overlaps_and_typoed`, `main`.
- Associated/type aliases: `notation`, `notation`.

## Control Flow
- `main` is the crate entry point and drives the test by instantiating the relevant types, calling trait methods, or forcing type checking.
- Annotated failing lines intentionally stop normal compilation with expected diagnostics.

## Dependencies
- Requires unstable feature gates: `return_type_notation`.

## Integration Points
- Inline `//~` annotations bind compiler diagnostics to exact source spans.
- The file feeds trait solving, projection normalization, associated item lookup, and diagnostic regression coverage.

## Risks
- Const evaluation and array-length use sites can expose ordering, overflow, or unevaluated-const regressions.
- Diagnostic wording and span placement are part of the test contract and can break the UI baseline even when semantics remain correct.
- Unstable feature gates mean the test may need updates when feature names, gates, or diagnostics evolve.

## Test/Build Signals
- Expected inline diagnostics: 6 marker(s), including `~^ ERROR expected function, found function `function``, `~| ERROR return type notation not allowed in this position yet`, `~^ ERROR expected type, found function `function``, `~^ ERROR cannot find function `method` in this scope`, `~| ERROR return type notation not allowed in this position yet`, `~^ ERROR cannot find type `method` in this scope`.

