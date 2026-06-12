# Research: sources/rust/compiler/rustc_const_eval/src/check_consts/qualifs.rs

## Purpose
This file defines structural const qualification for MIR values. A qualification is a conservative property that can make a value unsuitable for promotion or compile-time use, such as interior mutability, needing drop, or needing non-const drop. The file intentionally combines type-based fallback checks with value-based structural traversal so enum variants and aggregate fields are handled more precisely than a whole-type-only analysis.

## Important APIs/Data Structures
- `in_any_value_of_ty` builds a `ConstQualifs` record from the three qualification implementations plus any prior error taint.
- `Qualif` is the central trait. It names the dataflow analysis, exposes whether the qualification is cleared by moves, whether promoteds are allowed, how to read the corresponding `ConstQualifs` bit, how to classify any value of a type, and whether an ADT can be inspected structurally.
- `HasMutInterior` detects `UnsafeCell`/`!Freeze` through the `Freeze` lang item and trait selection with borrowck-aware typing environment handling.
- `NeedsDrop` delegates to `Ty::needs_drop` and treats ADTs with destructors as non-structural.
- `NeedsNonConstDrop` checks `[const] Destruct` obligations, using const context to choose `BoundConstness::Maybe` for const fns and `Const` for const/static contexts.
- `in_rvalue`, `in_place`, and `in_operand` are reusable structural visitors with early returns.

## Control Flow
Type fallback begins with `Q::in_any_value_of_ty`; structural value traversal starts at an MIR `Rvalue`, `Place`, or `Operand`. Aggregates inspect operands unless the ADT is a union or the qualification declares the ADT non-structural, in which case the whole rvalue type is classified. Places walk projections from leaf to base, treating index locals as qualification sources and `Deref` as a conservative barrier when the projected type can qualify. Operands propagate from copies/moves through places, inspect associated constants via `mir_const_qualif` when possible, and otherwise fall back to the operand type.

## Dependencies
The code depends on MIR data structures, `ConstQualifs`, `ConstCx`, `TyCtxt` inference contexts, lang items `Freeze` and `Destruct`, and trait selection through `ObligationCtxt`. It uses `ty::TypingEnv` and `TypingMode` to avoid borrowck cycles when checking `Freeze`.

## Integration Points
`resolver.rs` calls `in_rvalue` through its transfer function. Const-checking and promotion consume `ConstQualifs` from `mir_const_qualif`. Trait-associated constants, promoteds, and precise drop checking are integrated through `in_operand` and `ALLOW_PROMOTED`.

## Risks
The trait is deliberately broad and has a FIXME warning that it is dangerously general for the current use cases. Projection handling is conservative around dereferences, so it may reject values that are safe but cannot be reasoned about structurally. Trait solver ambiguity is treated as qualification, which is safe but can cause over-approximation. ADTs with destructors require type-based fallback because destructors can have bounds or mutate values during drop.

## Test/Build Signals
Good signals are const-check and promotion UI tests involving `UnsafeCell`, shared borrows, enum variants with drop fields, const drop, trait associated constants, promoteds, and opaque types. Build failures would likely appear as query cycles around `Freeze`/borrowck, changed `ConstQualifs` output, or promotion regressions.
