# Research: sources/rust/tests/ui/associated-inherent-types/inhabited-predicates.rs
## Purpose
This file is a inherent associated types UI test named `inhabited predicates`. It exercises successful compilation/execution, diagnostic output using a compact Rust test case rather than production library code.

## Important APIs/Data Structures
- ADTs: `PubTy`, `S`.
- Implementations/projections: `impl PubTy`.
- Functions: `foo`, `main`.
- Associated/type aliases: `PubAlias0`, `PrivAssocTy`.

## Control Flow
- `main` is the crate entry point and drives the test by instantiating the relevant types, calling trait methods, or forcing type checking.
- `impl` blocks connect concrete types to traits or inherent associated items, creating lookup and projection paths.
- Annotated failing lines intentionally stop normal compilation with expected diagnostics.

## Dependencies
- Requires unstable feature gates: `inherent_associated_types`.

## Integration Points
- The source is expected to compile cleanly under compiletest.
- Inline `//~` annotations bind compiler diagnostics to exact source spans.
- The file feeds trait solving, projection normalization, associated item lookup, and diagnostic regression coverage.

## Risks
- Assembly or unsafe blocks can hide codegen-sensitive assumptions; changes may pass type checking while altering backend requirements.
- Const evaluation and array-length use sites can expose ordering, overflow, or unevaluated-const regressions.
- Diagnostic wording and span placement are part of the test contract and can break the UI baseline even when semantics remain correct.
- Unstable feature gates mean the test may need updates when feature names, gates, or diagnostics evolve.

## Test/Build Signals
- Harness directives: `@ check-pass`.
- Expected inline diagnostics: 2 marker(s), including `~^ WARN: associated type `PubTy::PrivAssocTy` is more private than the item `PubAlias0``, `~^ WARN: associated type `PubTy::PrivAssocTy` is more private than the item `S::0``.

