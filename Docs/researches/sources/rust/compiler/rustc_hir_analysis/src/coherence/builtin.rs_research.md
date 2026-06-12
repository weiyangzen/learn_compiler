# Research: sources/rust/compiler/rustc_hir_analysis/src/coherence/builtin.rs

## Purpose

`builtin.rs` enforces special coherence and structural rules for compiler-known traits such as `Drop`, `AsyncDrop`, `Copy`, `Unpin`, `ConstParamTy`, `CoerceUnsized`, `DispatchFromDyn`, `Reborrow`, `CoerceShared`, and `CoercePointeeValidated`. It also computes `CoerceUnsizedInfo` used by later coercion/codegen paths.

## Important APIs/Data Structures

- `check_trait` is called for every coherent trait impl and dispatches to visitor functions only when the impl's trait matches a relevant lang item.
- `Checker` carries `TyCtxt`, the implemented trait id, the impl id, and the `ImplTraitHeader`.
- Builtin visitors include `visit_implementation_of_drop`, `visit_implementation_of_copy`, `visit_implementation_of_unpin`, `visit_implementation_of_const_param_ty`, `visit_implementation_of_coerce_unsized`, `visit_implementation_of_dispatch_from_dyn`, and `visit_implementation_of_coerce_pointee_validity`.
- Query/helper APIs include `coerce_unsized_info`, `reborrow_info`, `coerce_shared_info`, `structurally_normalize_ty`, `assert_field_type_is_reborrow`, `assert_field_type_is_copy`, and `infringing_fields_error`.
- `CoerceUnsizedInfo { custom_kind }` records whether a custom struct coercion is driven by one changed field.

## Control Flow

`check_trait` builds a `Checker` and tests each lang item in sequence. `Drop` and `AsyncDrop` are allowed only on local ADTs. `Copy` and `ConstParamTy` delegate to trait-selection helper predicates that explain infringing fields, destructor conflicts, invalid field visibility, non-exhaustive types, unsized const-param feature needs, or non-ADT impl targets. `Unpin` rejects manual impls for pin-projected ADTs when pin ergonomics is active.

The coercion visitors compute side-effecting validation queries. `coerce_unsized_info` validates source and target shapes for references, raw pointers, pattern types, and same-struct ADTs. For structs it ignores `PhantomData`, requires exactly one non-phantom field to change, registers an obligation for the changed field coercion, resolves regions, and returns the custom field index. `DispatchFromDyn` performs a similar same-struct and one-field validation but additionally enforces ABI-compatible transparent-like shapes and excludes unsupported ZST fields.

`reborrow_info` and `coerce_shared_info` enforce the current restricted rules for lifetime-parametric shared/reborrow coercions: one lifetime parameter, struct sources/targets, at most one data field, recursive trait obligations for changed fields, and `Copy` requirements when data fields are unchanged. `CoercePointeeValidated` can only come from compiler builtin derive machinery and requires a concrete transparent struct with at least one field.

## Dependencies

The module depends on rustc lang items, type layout, inference contexts, structural normalization, trait obligations, region resolution, builtin misc trait checks, diagnostics, HIR item inspection, `CoerceUnsizedInfo`, and `suggest_constraining_type_params`. It also uses `crate::errors` for most user diagnostics.

## Integration Points

`coherence/mod.rs` calls `builtin::check_trait` from `coherent_trait` after general coherence, unsafety, and orphan checks. `coerce_unsized_info` is registered as a query provider and can be demanded independently by type checking or codegen. `DispatchFromDyn` validation proactively ensures related `CoerceUnsized` impls are valid before reporting its own errors.

## Risks

These checks protect soundness-sensitive traits. Accepting invalid `Copy`, `ConstParamTy`, coercion, or dispatch impls can break layout, destructor, const-param equality, pointer metadata, or dyn-dispatch invariants. Struct coercion logic depends on exact field comparison, `PhantomData` filtering, one-field restrictions, and region obligations. The file also has solver-sensitive normalization paths where old- and next-solver behavior can diverge.

## Test/Build Signals

Build signals include successful lang-item resolution and query registration for `coerce_unsized_info`. Test signals should cover illegal `Drop` targets, `Copy` with destructors or non-copy fields, unsafe-field `Copy`, `ConstParamTy` infringing fields and feature gates, pin-projected `Unpin`, legal and illegal `CoerceUnsized` references/pointers/structs, multiple or zero changed fields, `DispatchFromDyn` ABI restrictions, `Reborrow` and `CoerceShared` lifetime/data-field limits, derived versus user-written `CoercePointeeValidated`, and diagnostics produced by `CoercePointee` derives.
