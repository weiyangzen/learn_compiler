# Research: sources/rust/tests/ui/associated-inherent-types/generic-associated-types-bad.rs
## Purpose
This file is a inherent associated types UI test named `generic associated types bad`. It exercises diagnostic output, revision-specific behavior using a compact Rust test case rather than production library code.
Source comments/directives give additional context: `[item]~^ ERROR the trait bound `String: Copy` is not satisfied`.

## Important APIs/Data Structures
- Traits: `bound`, `bound`, `bound`.
- ADTs: `Ty`.
- Implementations/projections: `impl Ty`.
- Functions: `main`, `user`.
- Associated/type aliases: `Pr`, `Static`.
- Constants: `_`.

## Control Flow
- `main` is the crate entry point and drives the test by instantiating the relevant types, calling trait methods, or forcing type checking.
- `impl` blocks connect concrete types to traits or inherent associated items, creating lookup and projection paths.

## Dependencies
- Requires unstable feature gates: `inherent_associated_types`.

## Integration Points
- The test is compiled in multiple named revisions, so behavior is compared across configuration variants.
- The file feeds trait solving, projection normalization, associated item lookup, and diagnostic regression coverage.

## Risks
- Const evaluation and array-length use sites can expose ordering, overflow, or unevaluated-const regressions.
- Diagnostic wording and span placement are part of the test contract and can break the UI baseline even when semantics remain correct.
- Unstable feature gates mean the test may need updates when feature names, gates, or diagnostics evolve.

## Test/Build Signals
- Harness directives: `@ revisions: item local region`.
- No inline error markers; compiletest treats this as a compile-only/pass-style source unless harness metadata says otherwise.

