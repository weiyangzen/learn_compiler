# Research: sources/rust/compiler/rustc_hir_analysis/src/variance/constraints.rs

## Purpose

This module builds the variance constraints used by the variance inference solver. It walks relevant crate items and records how each generic parameter appears in fields, signatures, aliases, constants, and type patterns.

## Important APIs and Data Structures

- `ConstraintContext<'a, 'tcx>` owns the `TermsContext`, canonical constant variance terms, and the collected `constraints`.
- `Constraint<'a>` records that an inferred variance variable appears under a `VarianceTerm`.
- `CurrentItem` tracks the start index for the item currently being analyzed.
- `add_constraints_from_crate(terms_cx)` constructs and returns a populated `ConstraintContext`.

## Control Flow

The crate pass visits HIR crate definitions and builds constraints for structs, unions, enums, their constructors, functions, associated functions, and lazy type aliases. Items without generics are skipped. ADTs contribute constraints from field types; function-like items contribute from their signatures; lazy aliases contribute from the alias type covariantly.

Type traversal is recursive. References include region variance and mutability-adjusted pointee variance; mutable pointers/references make the inner type invariant; function inputs are contravariant and outputs keep ambient variance; ADT/free-alias args compose ambient variance with the definition's declared or symbolic variance; projections, inherent aliases, opaque aliases, trait object args, and unevaluated const args are treated invariantly where needed. Parameter and early-bound region occurrences add constraints by index.

## Dependencies

The module depends on HIR crate item enumeration, `type_of`, `fn_sig`, `generics_of`, `variances_of`, `adt_def`, `DefKind`, and sibling `variance::terms` for `VarianceTerm`, `TermsContext`, `InferredIndex`, and transform terms.

## Integration Points

This is the constraint-construction phase consumed by the variance solver in the same module family. Remote definitions use already computed `tcx.variances_of`, while local definitions use symbolic inferred terms from `TermsContext`. Dump support later observes solved variances.

## Risks

Variance handling is easy to get subtly wrong around invariance boundaries: mutable references, trait objects, projections, const unevaluated args, pattern types, and lazy aliases. The pass bugs on unexpected unnameable or inference-containing types, so upstream lowering/type collection must avoid feeding unresolved forms. Constructor items for ADTs are included separately and must stay aligned with HIR crate item definitions.

## Test and Build Signals

Tests should cover variance of lifetimes and type params in structs/enums/unions, functions, associated functions, lazy aliases, projections, trait objects, mutable references, const generic expressions, and type patterns. Internal `#[rustc_dump_variances]` diagnostics are the direct validation signal.
