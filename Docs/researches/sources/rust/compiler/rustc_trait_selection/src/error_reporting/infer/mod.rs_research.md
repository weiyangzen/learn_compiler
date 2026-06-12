# Research: sources/rust/compiler/rustc_trait_selection/src/error_reporting/infer/mod.rs

## Purpose
This module is the main inference/type-error reporting implementation for `rustc_trait_selection`. It converts inference and relation failures into diagnostics, compares expected and found types for highlighted output, adds origin notes and targeted suggestions, and maps `ObligationCause` values to diagnostic error categories.

## Important APIs/Data Structures
The module extends `TypeErrCtxt` with public methods such as `type_error_struct_with_diag`, `report_mismatched_types`, `report_mismatched_consts`, `get_impl_future_output_ty`, `cmp_traits`, `cmp`, `note_type_err`, `report_and_explain_type_error`, `is_try_conversion`, and `same_type_modulo_infer`.

`SameTypeModuloInfer` implements `TypeRelation` to compare types while treating inference variables as compatible placeholders.

`FailureCode`, the `ObligationCauseExt` extension trait, and `ObligationCauseAsDiagArg` map type errors and obligation causes into structured diagnostic codes/arguments.

`TyCategory` classifies closures, opaque types, opaque futures, coroutines, and foreign types for extra labels.

Private helpers include `escape_literal`, `check_and_note_conflicting_crates`, `suggest_param_env_shadowing`, `note_error_origin`, function-signature comparison, expected/found string creation, tuple/array/literal suggestions, and type-difference highlighters.

## Control Flow
Callers enter through `report_mismatched_types` or `report_mismatched_consts`, which create a `TypeTrace` and delegate to `report_and_explain_type_error`. That function chooses an `ObligationCauseFailureCode`, creates the diagnostic, and calls `note_type_err`.

`note_type_err` resolves inference variables, optionally normalizes values for diagnostics, builds expected/found strings, labels the primary or secondary spans, checks conflicting crates, emits similar-type and opaque-type notes, triggers targeted suggestions, calls note/explain helpers, and finally records the error origin.

`cmp` recursively compares two types and returns two `DiagStyledString` values where differing fragments are highlighted and matching fragments may be elided. `cmp_fn_sig` does the same for function signatures, including lifetimes, safety, ABI, variadics, parameters, returns, and function item paths.

`type_error_additional_suggestions` inspects the expected/found pair and obligation cause to add suggestions for one-element tuples, byte/char/string literal confusion, missing `let` in let-chains, array length mismatches, and `?` conversion failures.

## Dependencies
This file depends heavily on compiler crates: `rustc_errors`, `rustc_hir`, `rustc_infer`, `rustc_middle`, `rustc_span`, `rustc_abi`, `rustc_data_structures`, and `rustc_macros`. It also imports local modules `note_and_explain`, `suggest`, `need_type_info`, `nice_region_error`, and `region`, plus crate modules for `TypeErrCtxt`, trait ambiguity diagnostics, solver normalization, inference relation APIs, and trait obligation types.

## Integration Points
Type checking, trait selection, fulfillment, and borrow/region reporting call this module when relation failures need diagnostics. It bridges raw `TypeError`, `ValuePairs`, `TypeTrace`, `ParamEnv`, and `ObligationCause` data to `rustc_errors` diagnostics.

The module integrates with `need_type_info.rs` for unresolved inference diagnostics and with `nice_region_error` submodules for lifetime-specific reporting. It also calls trait-selection helpers to explain ambiguity and private candidate shadowing.

## Risks
Diagnostic code is sensitive to inference resolution, normalization, spans, macro expansions, and hidden compiler-generated types. Over-eager notes can cascade after earlier errors, so many paths downgrade diagnostics when `Error` types are present. Type comparison must avoid exposing unreadable opaque future or closure internals unless they help. Suggestion spans must be precise; malformed multipart suggestions can cause bad fixes or ICEs.

## Test/Build Signals
Build signals require all diagnostic structs in `crate::errors` to match fields populated here. UI tests outside this listed subset likely validate exact diagnostic text, labels, and suggestions. Within the listed files, `need_type_info.rs` and `different_lifetimes.rs` depend on the module structure and shared `TypeErrCtxt` diagnostics.
