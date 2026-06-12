# Research: sources/rust/compiler/rustc_ty_utils/src/structural_match.rs

## Purpose

`structural_match.rs` implements the `has_structural_eq_impl` query. It checks whether an ADT type itself has the compiler-injected `StructuralPartialEq` marker associated with `#[derive(PartialEq)]`.

## Important APIs and Data Structures

- `provide` assigns `providers.has_structural_eq_impl`.
- `has_structural_eq_impl` builds an inference context and obligation context.
- It registers a bound requiring the `StructuralPeq` lang item for the ADT type.

## Control Flow

The query creates a non-body-analysis inference context, registers the `adt_ty: StructuralPartialEq` obligation under an empty param env, and evaluates obligations with ambiguity treated as an error. It returns true only when no fulfillment errors remain. It deliberately does not report fulfillment errors to users.

## Dependencies

The file depends on `TyCtxtInferExt`, `ObligationCtxt`, `ObligationCause`, `TypingMode`, `ParamEnv`, and the `StructuralPeq` language item.

## Integration Points

The query supports pattern matching and const-pattern structural-match logic that must know whether a type has derived structural equality without exposing the internal marker trait in diagnostics.

## Risks

The check is intentionally shallow and does not recursively validate fields. Reporting errors here would leak implementation details and interfere with future-incompatibility linting. Ambiguity is treated as failure, which is conservative.

## Test and Build Signals

Signals include const-pattern and structural-match tests distinguishing derived `PartialEq` from manual impls, no diagnostics mentioning `StructuralPartialEq`, and no fulfillment reporting from this query path.
