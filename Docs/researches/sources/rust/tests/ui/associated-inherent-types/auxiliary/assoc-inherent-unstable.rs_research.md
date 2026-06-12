# Research: sources/rust/tests/ui/associated-inherent-types/auxiliary/assoc-inherent-unstable.rs
## Purpose
This file is a inherent associated types UI test named `assoc inherent unstable`. It exercises the compiler behavior encoded by the source using a compact Rust test case rather than production library code.

## Important APIs/Data Structures
- ADTs: `Owner`.
- Implementations/projections: `impl Owner`.
- Associated/type aliases: `Data`.

## Control Flow
- The file is primarily item-level: declarations themselves create the compiler obligations under test.
- `impl` blocks connect concrete types to traits or inherent associated items, creating lookup and projection paths.

## Dependencies
- Requires unstable feature gates: `staged_api`, `inherent_associated_types`.
- Acts as an auxiliary crate source compiled for another UI test.

## Integration Points
- The file feeds trait solving, projection normalization, associated item lookup, and diagnostic regression coverage.

## Risks
- Const evaluation and array-length use sites can expose ordering, overflow, or unevaluated-const regressions.
- Unstable feature gates mean the test may need updates when feature names, gates, or diagnostics evolve.

## Test/Build Signals
- No inline error markers; compiletest treats this as a compile-only/pass-style source unless harness metadata says otherwise.
- Relevant attributes include `#[stable(feature = "main", since = "1.0.0")]`, `#[unstable(feature = "data", issue = "none")]`.

