# Research: sources/rust/tests/ui/associated-inherent-types/fall-back-to-trait-candidate.rs
## Purpose
This file is a inherent associated types UI test named `fall back to trait candidate`. It exercises successful compilation/execution using a compact Rust test case rather than production library code.
Source comments/directives give additional context: `Ensure that IAT selection doesn't hard error on associated type paths that could refer to`; `an inherent associated type if we can't find an applicable inherent candidate since there`; `might still be valid trait associated type candidates.`; `FIXME(#142006): This only covers the bare minimum, we also need to disqualify inherent`.

## Important APIs/Data Structures
- Traits: `associated`, `Trait`.
- ADTs: `Type`.
- Implementations/projections: `impl Trait for Type`.
- Functions: `scope`, `scope`, `main`.
- Associated/type aliases: `paths`, `if`, `candidates`, `AssocTy`, `AssocTy`.

## Control Flow
- `main` is the crate entry point and drives the test by instantiating the relevant types, calling trait methods, or forcing type checking.
- `impl` blocks connect concrete types to traits or inherent associated items, creating lookup and projection paths.
- `match` expressions exercise pattern resolution and exhaustiveness against associated constants or projected types.

## Dependencies
- Requires unstable feature gates: `inherent_associated_types`.

## Integration Points
- The source is expected to compile cleanly under compiletest.
- The file feeds trait solving, projection normalization, associated item lookup, and diagnostic regression coverage.

## Risks
- Trait-solver behavior around opaque types, trait objects, or higher-ranked binders is easy to regress with normalization changes.
- Const evaluation and array-length use sites can expose ordering, overflow, or unevaluated-const regressions.
- Unstable feature gates mean the test may need updates when feature names, gates, or diagnostics evolve.

## Test/Build Signals
- Harness directives: `@ check-pass`.
- No inline error markers; pass/fail is determined by successful compilation or execution.

