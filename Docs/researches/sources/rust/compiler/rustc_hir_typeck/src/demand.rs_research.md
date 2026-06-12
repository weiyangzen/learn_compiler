# Research: sources/rust/compiler/rustc_hir_typeck/src/demand.rs

## Purpose

`demand.rs` provides the `FnCtxt` demand layer: APIs that require subtyping, equality, or coercion between expected and actual types, then convert failures into diagnostics and targeted suggestions. It is less about type relation mechanics and more about where to report mismatches, how to label their causes, and which fix suggestions to try.

The module is a diagnostic hub for type mismatches caused by assignments, let annotations, method calls, loop breaks, coercions, literals, conversions, deref mistakes, missing semicolons, and generic-return inference.

## Important APIs/Data Structures

- `FnCtxt::demand_suptype`, `demand_suptype_diag`, and `demand_suptype_with_origin` require `expected` to be a supertype of `actual`.
- `FnCtxt::demand_eqtype`, `demand_eqtype_diag`, and `demand_eqtype_with_origin` require exact type equality.
- `FnCtxt::demand_coerce` and `demand_coerce_diag` require expression coercion to an expected type and emit suggestions on failure.
- `FnCtxt::emit_coerce_suggestions` and `emit_type_mismatch_suggestions` coordinate the ordered suggestion pipeline.
- `FnCtxt::note_source_of_type_mismatch_constraint` tries to find where a local binding first became incompatible with an expected type.
- `FnCtxt::annotate_loop_expected_due_to_inference`, `annotate_expected_due_to_let_ty`, `annotate_mut_binding_to_immutable_binding`, and `annotate_alternative_method_deref` add contextual labels or suggestions.
- `FnCtxt::get_conversion_methods_for_diagnostic`, `has_only_self_parameter`, `maybe_get_block_expr`, and `is_destruct_assignment_desugaring` are diagnostic helpers.
- `TypeMismatchSource<'tcx>` distinguishes direct expected-type mismatch from method-argument mismatch traced through a receiver.

## Control Flow

The simple demand APIs call `self.at(...).sup(...)` or `self.at(...).eq(...)`, register obligations on success, and convert `TypeError` into `report_mismatched_types` diagnostics on failure.

`demand_coerce_diag` resolves the expected type, attempts `FnCtxt::coerce`, and returns immediately on success. On failure it remaps `assert_eq!` macro internals back to user expressions when possible, marks the context as tainted by an unreported coercion error, reports the mismatched types, and calls `emit_coerce_suggestions`.

`emit_coerce_suggestions` adds labels for let annotations, loop inference, and mutable-reference assignment patterns, filters out cases that would produce poor messages, delegates to `emit_type_mismatch_suggestions`, and then adds additional notes for `Clone`, interior mutation, range literals, missing tail expressions, and generic return-type influence.

`emit_type_mismatch_suggestions` runs a prioritized chain of suggestion methods. The `||` chain means the first successful suggestion suppresses later alternatives and the generic source-of-constraint note. This ordering is part of the diagnostic behavior.

`note_source_of_type_mismatch_constraint` is the deepest local analysis in the file. It finds a local binding, collects all uses within the current body, creates fresh inference stand-ins for existing inference variables, derives an ideal expected type when needed, and walks adjacent uses to find where the binding became incompatible. For method receiver cases, it may re-probe the selected method and identify the argument that forced the receiver's type.

Loop annotation climbs HIR parents to determine whether the failing expression is inside a `break`, then finds the corresponding loop or labeled block. It either points to the coercion reason for the loop type or scans sibling `break` expressions to identify the one that established the expected type.

## Dependencies

The file depends on HIR traversal (`rustc_hir::intravisit::Visitor`) to find expression uses and break statements. It uses inference relation APIs with `DefineOpaqueTypes::Yes`, `BottomUpFolder` for freshening inference variables, method probing from `super::method::probe`, and many `FnCtxt` diagnostic helpers defined outside this file.

It depends on `coercion.rs` through `FnCtxt::coerce` and `AllowTwoPhase`, and on `rustc_middle::ty::error::{ExpectedFound, TypeError}` for mismatch classification. It also relies on `typeck_results` to read node types, adjusted expression types, and type-dependent method definitions.

## Integration Points

Demand APIs are called by expression, statement, pattern, call, assignment, and return checking code whenever the compiler has an expected type. The diagnostics emitted here are often the primary user-facing messages for type-check failures.

The module integrates with macro diagnostics through `adjust_expr_for_assert_eq_macro`, assignment checking through destruct-assignment suppression and mutable binding suggestions, method lookup through diagnostic probing, and branch/loop checking through loop inference labels.

Because it returns the expected type from `demand_coerce` after an error instead of propagating an error type, downstream uses of bindings can still produce useful diagnostics.

## Risks

The suggestion chain is order-sensitive. Adding a successful suggestion earlier can suppress more useful later labels; adding one later may never run in common cases.

Many routines are heuristic and rely on HIR parent shapes, source spans, and successful method re-probing. Macro expansions, desugarings, and delayed type information can cause false negatives, so the code often returns silently rather than risking incorrect suggestions.

`note_source_of_type_mismatch_constraint` performs local re-inference and method lookup for diagnostics. Changes can accidentally register obligations, alter inference state, or blame the wrong expression if not kept inside safe probing/freshening patterns.

Coercion failure handling deliberately taints the context before emitting diagnostics. Removing or changing this can expose delayed bugs or duplicate errors.

## Test/Build Signals

Important tests are UI diagnostics for mismatched types, let/assignment expected-type labels, `assert_eq!` mismatches, method receiver/argument blame, missing semicolon suggestions, loop break type inference, mutable reference assignment suggestions, `Self` literal hints, conversion method suggestions, and generic argument return-type notes.

Build signals should include stderr snapshot changes, because most behavior here is diagnostic wording, span labeling, applicability, and suggestion ordering rather than simple pass/fail type acceptance.
