# Research: sources/rust/tests/ui/associated-inherent-types/dont-select-if-disabled.rs
## Purpose
This file is a inherent associated types UI test named `dont select if disabled`. It exercises diagnostic output using a compact Rust test case rather than production library code.
Source comments/directives give additional context: `Regression test for #113265.`; `Don't perform selection if the feature is not enabled to prevent cycle errors`; `that exist due to current limitations of the implementation from masking the`; `feature-gate error. See the aforementioned issue.`.

## Important APIs/Data Structures
- ADTs: `S`.
- Implementations/projections: `impl S`.
- Functions: `main`.
- Associated/type aliases: `impl`, `P`.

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
- Diagnostic wording and span placement are part of the test contract and can break the UI baseline even when semantics remain correct.

## Test/Build Signals
- Expected inline diagnostics: 2 marker(s), including `~ ERROR ambiguous associated type`, `~ ERROR inherent associated types are unstable`.

