# Research: sources/rust/compiler/rustc_traits/src/type_op.rs

## Purpose
This file implements provider wrappers for canonical type operations used by borrow checking and trait reasoning: ascribing user types, normalizing types/clauses/signatures, and proving predicates.

## Important APIs/Data Structures
Providers include `type_op_ascribe_user_type`, `type_op_normalize_ty`, `type_op_normalize_clause`, `type_op_normalize_fn_sig`, `type_op_normalize_poly_fn_sig`, and `type_op_prove_predicate`. The public helper `type_op_prove_predicate_with_cause` supports diagnostics with a custom cause.

## Control Flow
Each provider enters a canonical trait query. Normalization delegates to `query_normalize`, registers emitted obligations, and returns the normalized value. Predicate proving registers an `Obligation` in the obligation context and otherwise returns unit.

## Dependencies
Dependencies include `TyCtxtInferExt`, canonical query input/response types, `QueryNormalizeExt`, type-op marker structs from `rustc_trait_selection`, and `ObligationCtxt`.

## Integration Points
The type-op queries are consumed by MIR borrow checking, diagnostics, and trait-selection wrappers. The re-export in `lib.rs` makes the custom-cause predicate helper available outside the crate.

## Risks
These providers intentionally defer obligation success or failure to canonical query fulfillment. Dropping or failing to register normalization obligations would make normalized values appear valid without their required predicates.

## Test/Build Signals
NLL diagnostics, HRTB errors, user type ascription tests, and normalization query tests are the relevant signals. Compilation validates that each type-op provider matches the query declarations.
