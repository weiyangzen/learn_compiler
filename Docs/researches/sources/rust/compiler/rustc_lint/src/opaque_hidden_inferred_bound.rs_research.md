# Research: sources/rust/compiler/rustc_lint/src/opaque_hidden_inferred_bound.rs

## Purpose

This file implements `opaque_hidden_inferred_bound`, a late lint warning when nested `impl Trait` used in associated type equality bounds is not general enough to satisfy the associated type's declared bounds, even though hidden type inference allowed it.

## Important APIs and Data Structures

The pass is `OpaqueHiddenInferredBound`. It checks `hir::TyKind::OpaqueDef`. Key type-system tools are inference contexts, explicit item bounds, `ty::ClauseKind::Projection`, projection types, `BottomUpFolder`, `ObligationCtxt`, normalization, and obligation evaluation. Local diagnostics are `OpaqueHiddenInferredBoundLint` and `AddBound`, both derive-based.

## Control Flow

`check_ty` ignores non-opaque types and RPITIT trait methods without bodies. For each explicit bound of the opaque type, it enters binders and processes projection predicates. It skips known accepted patterns involving child opaques in RPIT/async returns and `Self` in async trait contexts. It constructs the projection type, replaces occurrences with the assigned term, then checks each bound declared on the associated type. If the replaced predicate cannot be proven, it emits a warning, optionally suggesting an added trait bound on the opaque type.

## Dependencies

Dependencies include HIR opaque origins, type folding, trait predicate printing, inference, trait selection obligations, spans, and late lint emission.

## Integration Points

This is tightly integrated with opaque type checking and trait obligation evaluation. Its suggestions edit the opaque definition span and print trait refs using compiler type-printing helpers.

## Risks

This lint encodes compatibility exceptions. Removing or misapplying them could warn on accepted RPIT or async trait patterns. Obligation ambiguity is skipped, so some cases may go unreported.

## Test/Build Signals

Build catches trait-selection API drift. UI tests should cover associated type bounds, nested opaques, type alias impl trait, RPIT exceptions, async trait `Self`, ambiguous obligations, and add-bound suggestions.
