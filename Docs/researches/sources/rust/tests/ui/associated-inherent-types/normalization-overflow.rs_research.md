# Research: sources/rust/tests/ui/associated-inherent-types/normalization-overflow.rs
## Purpose
This file is a inherent associated types UI test named `normalization overflow`. It exercises diagnostic output, revision-specific behavior using a compact Rust test case rather than production library code.
Source comments/directives give additional context: `FIXME(fmease): I'd prefer to report a cycle error here instead of an overflow one.`; `[current]~^ ERROR: overflow evaluating associated type `T::This``; `[next]~^^ ERROR: type mismatch resolving `T::This normalizes-to _``.

## Important APIs/Data Structures
- ADTs: `T`.
- Implementations/projections: `impl T`.
- Functions: `main`.
- Associated/type aliases: `This`, `mismatch`.

## Control Flow
- `main` is the crate entry point and drives the test by instantiating the relevant types, calling trait methods, or forcing type checking.
- `impl` blocks connect concrete types to traits or inherent associated items, creating lookup and projection paths.
- `match` expressions exercise pattern resolution and exhaustiveness against associated constants or projected types.

## Dependencies
- Requires unstable feature gates: `inherent_associated_types`, `rustc_attrs`.

## Integration Points
- The test is compiled in multiple named revisions, so behavior is compared across configuration variants.
- The file feeds trait solving, projection normalization, associated item lookup, and diagnostic regression coverage.

## Risks
- Const evaluation and array-length use sites can expose ordering, overflow, or unevaluated-const regressions.
- Diagnostic wording and span placement are part of the test contract and can break the UI baseline even when semantics remain correct.
- Unstable feature gates mean the test may need updates when feature names, gates, or diagnostics evolve.

## Test/Build Signals
- Harness directives: `@ revisions: current next`, `@ ignore-compare-mode-next-solver (explicit revisions)`, `@ [next] compile-flags: -Znext-solver`.
- No inline error markers; compiletest treats this as a compile-only/pass-style source unless harness metadata says otherwise.

