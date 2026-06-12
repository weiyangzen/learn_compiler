# Research: sources/rust/compiler/rustc_mir_build/src/thir/pattern/const_to_pat.rs

## Purpose
This file converts constants used in patterns into THIR pattern trees. It evaluates named constants when needed, converts valtrees into structural patterns, rejects invalid constant-pattern types, enforces structural matching rules, and builds diagnostics for non-structural `PartialEq`, generic-dependent constants, pointer/function/union patterns, unsized references, and NaN floats.

## Important APIs and Data Structures
`PatCtxt::const_to_pat` is the entry point from pattern lowering. It accepts a `ty::Const`, expected type, HIR id, and span, then dispatches through `ConstToPat`.

`ConstToPat` stores `TyCtxt`, `TypingEnv`, source span, HIR id, and the original constant. It provides `unevaluated_to_pat`, `valtree_to_pat`, `lower_field_values_to_fieldpats`, `mk_err`, and `type_marked_structural`.

`PartialEqImplStatus` records whether a type has `PartialEq`, whether the impl is derived, whether it has `StructuralPartialEq`, and the relevant non-blanket impl id.

`type_has_partial_eq_impl` checks trait obligations and non-blanket impls for `PartialEq` and `StructuralPeq`. `extend_type_not_partial_eq` walks nested ADTs to enrich diagnostics.

The generated THIR structures include `PatKind::Constant`, `PatKind::Variant`, `PatKind::Leaf`, `PatKind::Slice`, `PatKind::Array`, `PatKind::Deref`, and `PatKind::Error`.

## Control Flow
`const_to_pat` creates a converter and dispatches by constant kind. Unevaluated constants go to `unevaluated_to_pat`; already evaluated `Value` constants go directly to `valtree_to_pat`.

`unevaluated_to_pat` erases/anonymizes regions and normalizes the typing environment for post-analysis-style const evaluation, then calls `const_eval_resolve_for_typeck`. Evaluation failures become delayed bugs or user errors depending on whether the original constant already emitted an error. Too-generic constants produce labels on generic parameters.

After successful evaluation, `unevaluated_to_pat` recursively converts the valtree to a THIR pattern. If the result does not already contain errors, it verifies that the type has a usable `PartialEq` implementation. It marks `PatExtra::expanded_const` with the constant definition for later diagnostics.

`valtree_to_pat` recursively maps valtree structure according to the type. Enums use the first valtree element as the variant index; structs and tuples become `Leaf`; slices and arrays become sequence patterns; references become deref patterns if the pointee is string, slice, or sized; scalar values become constants. It emits errors for non-structural ADTs, NaN floats, unsized pointees, invalid types, and cases that should not reach valtree conversion.

## Dependencies
This file depends on CTFE/type-level constants (`ty::Const`, `ty::Value`, valtrees), `TyCtxt` const evaluation, trait selection and inference helpers, HIR lang items for `PartialEq` and `StructuralPeq`, ADT and variant metadata, and diagnostics from `crate::errors`.

It uses `find_attr!(AutomaticallyDerived)` to distinguish derived `PartialEq` from manual implementations and queries `tcx.non_blanket_impls_for_ty` to locate relevant impls.

## Integration Points
Pattern lowering in `pattern/mod.rs` calls `const_to_pat` for literal and named constant patterns. Match checking later reads `PatExtra::expanded_const` to explain constants that look like bindings.

The conversion aligns constant-pattern semantics with structural equality: aggregates are decomposed into nested patterns only when their type is structurally matchable. Diagnostics suggest replacing problematic constant patterns with equality checks in match guards, if-let chains, or let-else rewrites when source context permits.

## Risks
The file relies on valtrees lacking type information, so the caller must provide the correct type. Mismatches can produce wrong pattern structure or ICEs.

Structural matching rules are subtle and tied to trait selection. Changes to `PartialEq`, `StructuralPartialEq`, derive markings, or valtree construction can require updates here.

The CTFE environment intentionally reveals opaques more aggressively than would be theoretically ideal, because CTFE does so during type checking. This is documented as a compromise and can be sensitive to future opaque-type changes.

Reference and raw pointer handling is nuanced: some raw pointers reaching `valtree_to_pat` are allowed because valtree construction already vetted them as integers, while other pointer-like constants are rejected earlier.

## Test and Build Signals
Relevant tests cover constant patterns for structs, enums, tuples, arrays, slices, strings, references, floats and NaN, raw pointers, unions, function pointers, generic constants, associated constants, manual vs derived `PartialEq`, structural equality diagnostics, and suggestions that rewrite patterns into equality checks.

Build signals include changes to `ty::ConstKind`, valtree APIs, trait-selection APIs, `PatKind`, or structural-match marker traits. UI diagnostics are a major regression surface.
