# Research: sources/rust/compiler/rustc_hir_analysis/src/check/check.rs

## Purpose
Central HIR-analysis validation module for item types and well-formedness-adjacent checks. It validates ABI use, ADT representation constraints, statics, opaque types, trait impl items, specialization, SIMD/scalable-vector layout constraints, type aliases, enum discriminants, coroutine obligations, and region-dependent goals.

## Important APIs/Data Structures
- Public or crate-visible entrypoints include `check_abi`, `check_custom_abi`, `check_item_type`, `check_specialization_validity`, `check_packed`, `check_packed_inner`, `check_transparent`, `check_coroutine_obligations`, and `check_potentially_region_dependent_goals`.
- ADT helpers include `check_struct`, `check_union`, `check_union_fields`, `allowed_union_or_unsafe_field`, `check_enum`, `detect_discriminant_duplicate`, `check_simd`, and `check_scalable_vector`.
- Opaque helpers include `check_opaque`, `check_opaque_for_cycles`, `check_opaque_meets_bounds`, `best_definition_site_of_opaque`, `sanity_check_found_hidden_type`, `check_opaque_precise_captures`, and `opaque_type_cycle_error`.
- Trait impl helpers include `check_impl_items_against_trait`, `check_overriding_final_trait_item`, and missing-item/specialization flows.

## Control Flow
`check_item_type` is the main dispatcher over `DefKind`. It forces required queries (`generics_of`, `type_of`, `predicates_of`, `fn_sig`, `codegen_fn_attrs`, associated items), then calls specialized validators. Several branches return early to avoid unnecessary direct HIR dependencies once query-driven checks are complete. Opaque checking validates precise captures, expansion cycles, bounds against hidden types, well-formedness, and hidden type consistency. Trait impl checking compares each impl item against its trait item, enforces specialization/defaultness rules, reports missing required items, and rejects negative impl bodies.

## Dependencies
This file depends broadly on rustc internals: HIR, middle `ty`, inference, trait selection, layout, target ABI mapping, lints, diagnostics, stability evaluation, and well-formedness checking helpers. It also consumes lang items such as `Sized`, `Copy`, and `BikeshedGuaranteedNoDrop`.

## Integration Points
HIR analysis queries call these checks for compiler item validation before later MIR/codegen assumptions. Foreign module validation connects AST/HIR ABI data with target ABI support. ADT checks feed layout invariants. Trait impl validation integrates with coherence, specialization, RPITIT refinement, and default body stability. Opaque checks bridge HIR typeck, borrowck-discovered hidden types, and item bounds.

## Risks
The file has very high blast radius. Query forcing order can affect dependency cycles and diagnostic timing. Opaque-type logic contains compatibility hacks for rustdoc and old/new trait solvers. Representation checks depend on layout computations that may fail for generic or invalid types. Diagnostic wording and spans are heavily tested. Adding new `DefKind`s or HIR forms requires updating dispatcher logic.

## Test/Build Signals
Primary signals are rustc UI suites for ABI errors, union field validity, uninhabited statics, opaque type cycles/bounds/captures, trait impl item mismatch, specialization, `repr(transparent)`, `repr(packed)`, SIMD/scalable vectors, enum discriminants, type alias parameter usage, coroutine obligations, and next-solver region-dependent goals. Compiler build also catches query API drift.
