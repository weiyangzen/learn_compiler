# Research: sources/rust/tests/ui/associated-inherent-types/private-in-public.rs
## Purpose
This file is a inherent associated types UI test named `private in public`. It exercises successful compilation/execution, diagnostic output using a compact Rust test case rather than production library code.

## Important APIs/Data Structures
- ADTs: `PubTy`, `PrivTy`.
- Implementations/projections: `impl PubTy`, `impl PrivTy`.
- Associated/type aliases: `PubAlias0`, `PubAlias1`, `PubAlias2`, `PrivAssocTy`, `PubAssocTy`, `PubAssocTy`.

## Control Flow
- The file is primarily item-level: declarations themselves create the compiler obligations under test.
- `impl` blocks connect concrete types to traits or inherent associated items, creating lookup and projection paths.
- Annotated failing lines intentionally stop normal compilation with expected diagnostics.

## Dependencies
- Requires unstable feature gates: `inherent_associated_types`.

## Integration Points
- The source is expected to compile cleanly under compiletest.
- Inline `//~` annotations bind compiler diagnostics to exact source spans.
- The file feeds trait solving, projection normalization, associated item lookup, and diagnostic regression coverage.

## Risks
- Const evaluation and array-length use sites can expose ordering, overflow, or unevaluated-const regressions.
- Diagnostic wording and span placement are part of the test contract and can break the UI baseline even when semantics remain correct.
- Unstable feature gates mean the test may need updates when feature names, gates, or diagnostics evolve.

## Test/Build Signals
- Harness directives: `@ check-pass`.
- Expected inline diagnostics: 3 marker(s), including `~^ WARNING associated type `PubTy::PrivAssocTy` is more private than the item `PubAlias0``, `~^ WARNING type `PrivTy` is more private than the item `PubAlias1``, `~^ WARNING type `PrivTy` is more private than the item `PubAlias2``.

