# Research: sources/rust/compiler/rustc_hir_analysis/src/check/compare_eii.rs

## Purpose
Compares externally implementable item implementations against their foreign declarations. It checks that functions and statics marked through EII attributes match the target declaration structurally and by type.

## Important APIs/Data Structures
- `compare_eii_function_types` validates function EIIs.
- `compare_eii_statics` validates static EIIs.
- `check_eii_target` ensures the resolved foreign item has the expected kind, mutability, and safety.
- `check_is_structurally_compatible`, `check_no_generics`, `check_early_region_bounds`, and `check_number_of_arguments` run pre-type structural checks.
- Diagnostic helpers include `report_number_of_arguments_mismatch`, `report_eii_mismatch`, `extract_spans_for_error_reporting`, and `get_declaration_sig`.

## Control Flow
Function comparison first validates the target and structural compatibility. It builds a non-body inference context, instantiates and liberates the declaration signature, instantiates the implementation signature with fresh args, normalizes both, and checks that the declaration signature is a supertype of the implementation signature. It then registers well-formedness obligations for implementation input/output types, evaluates obligations, and resolves regions. Static comparison performs analogous target/type subtyping and obligation/region checks with an empty parameter environment.

## Dependencies
Depends on HIR item/signature access, type inference, trait obligation contexts, compare-impl-item helpers for early-bound region counting, EII attribute metadata, and structured diagnostics from `crate::errors`.

## Integration Points
Called by HIR analysis for items that implement foreign declarations via EII attributes. It mirrors parts of impl-item comparison but handles freestanding items without self receiver logic. Name resolution and attribute target checking are expected to catch some invalid cases earlier; this file includes recovery to avoid ICEs.

## Risks
EII currently rejects or warns on generics in specific macro-resolution cases, so macro-generated implementations need careful handling. Span extraction depends on local HIR signatures where available and falls back for external declarations. Type suggestions avoid async output rewrites. Incorrect subtyping direction would accept incompatible EIIs or reject valid ones.

## Test/Build Signals
Expected coverage comes from EII UI tests for wrong target kind, static mutability/safety mismatch, generic EIIs, argument count mismatch, function signature mismatch, lifetime/bounds mismatch, and fulfillment errors.
