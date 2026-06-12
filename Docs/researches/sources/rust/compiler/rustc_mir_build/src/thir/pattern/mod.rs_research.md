# Research: sources/rust/compiler/rustc_mir_build/src/thir/pattern/mod.rs

## Purpose
This file lowers HIR patterns into THIR patterns and wires in pattern validation support. It handles binding modes, pattern adjustments, range endpoints, literals and named constants, tuple/struct/variant/slice/array/or/guard patterns, user type ascriptions, and Rust 2024 pattern migration diagnostics.

## Important APIs and Data Structures
`pat_from_hir` is the main entry point used by `ThirBuildCx`. It creates `PatCtxt`, lowers one HIR pattern, attaches let-statement type ascriptions when present, and emits any Rust 2024 migration diagnostic.

`PatCtxt` holds the upper `ThirBuildCx`, `TyCtxt`, `TypingEnv`, `TypeckResults`, and optional `PatMigration`.

`lower_pattern` applies type-checker pattern adjustments by wrapping the unadjusted pattern in `PatKind::Deref`, `PatKind::DerefPattern`, or pinned deref nodes in reverse adjustment order.

`lower_pattern_unadjusted` dispatches on HIR pattern kinds and produces THIR `PatKind` values.

Specialized helpers include `lower_pattern_range_endpoint`, `error_on_literal_overflow`, `lower_pattern_range`, `lower_tuple_subpats`, `lower_patterns`, `lower_opt_pattern`, `slice_or_array_pattern`, `lower_variant_or_leaf`, `lower_path`, and `lower_pat_expr`.

This module reexports `check_match::check_match`, and declares the `check_match`, `const_to_pat`, and `migration` submodules.

## Control Flow
Pattern lowering starts in `pat_from_hir`. It optionally enables migration tracking for the root pattern, then calls `lower_pattern`.

`lower_pattern` obtains pattern adjustments from `TypeckResults`. It first lowers the unadjusted HIR pattern, skipping some explicit ref patterns if type checking marked them as skipped. It then folds adjustments in reverse so the outer THIR pattern has the least-dereferenced source type. Migration tracking is entered and left around reference-deref adjustments.

`lower_pattern_unadjusted` maps HIR forms to THIR forms. Wild, missing, never, and error patterns are direct. Expression and range patterns delegate to constant/range lowering. Reference, deref, and box patterns produce deref-shaped THIR nodes. Tuples and tuple structs expand dot-dot gaps into field positions. Bindings preserve binding mode, local id, variable type, shorthand status, primary-binding status, and optional subpattern.

Struct and tuple-struct patterns use `typeck_results.qpath_res` and `field_index` to build `FieldPat` lists, then `lower_variant_or_leaf` decides whether the result is an enum `Variant` or a structural `Leaf`.

`lower_pat_expr` handles pattern expressions: paths go through `lower_path`; literals are converted to typed constants and then to THIR patterns via `const_to_pat`.

Range lowering converts each endpoint to a temporary constant pattern, extracts finite valtree bounds, validates empty ranges, collapses inclusive equal finite ranges into a constant pattern, and stores endpoint ascriptions on the resulting range pattern.

## Dependencies
This module depends on HIR pattern and pattern-expression structures, type-checker pattern adjustments and binding modes, THIR pattern structures, ADT metadata, canonical user type annotations, range endpoint comparison, constant literal conversion, and diagnostics from `crate::errors`.

It calls `const_to_pat` for constant/literal decomposition and `PatMigration` for edition migration diagnostics. It calls `crate::thir::util::user_args_applied_to_ty_of_hir_id` to preserve user-supplied generic type information.

## Integration Points
`ThirBuildCx` calls this file for function parameters, let statements, match arms, let expressions, and guard patterns. Guard patterns call back into expression lowering through `upper.mirror_expr(condition)`.

The produced `PatExtra` ascriptions and `expanded_const` metadata support later MIR building, type diagnostics, and match checking. `check_match` consumes lowered THIR patterns for exhaustiveness and usefulness analysis.

Rust 2024 migration integrates here because lowering sees both the final binding modes and the implicit deref adjustments required to explain and suggest source rewrites.

## Risks
Pattern adjustment order is critical. Reversing or mis-typing adjustment wrappers would change match semantics for reference and deref patterns.

Range endpoint lowering assumes endpoint expression lowering produces a constant pattern. When recovery paths violate that assumption it emits delayed bugs or error patterns.

Binding lowering carefully adjusts spans and types for `ref` bindings. Mistakes can affect diagnostics, variable declarations, and MIR construction.

Named constants, unit variants, associated constants, const params, statics, and non-const paths share similar syntax but diverge semantically. The path-lowering branch is a common source of subtle diagnostics regressions.

## Test and Build Signals
Relevant tests cover reference/deref patterns, Rust 2024 binding mode migration, range patterns including overflow and empty ranges, literal and byte/string patterns, named constants and associated constants, struct/tuple/enum patterns, or-patterns, guard patterns, let type ascriptions, slice and array patterns, pin and box patterns, and error recovery.

Build signals include changes to HIR `PatKind` or `PatExprKind`, `PatAdjustment`, THIR `PatKind`, `TypeckResults` pattern maps, and user type annotation structures.
