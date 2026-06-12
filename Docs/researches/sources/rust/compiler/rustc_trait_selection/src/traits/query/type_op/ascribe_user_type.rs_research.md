# Research: sources/rust/compiler/rustc_trait_selection/src/traits/query/type_op/ascribe_user_type.rs

## Purpose

`ascribe_user_type.rs` implements the `AscribeUserType` type operation. It relates a MIR-inferred type to an explicit user type annotation or `type_of` item reference, registers the associated well-formedness and item predicates, and supports re-running with a more precise span for NLL diagnostics.

## Important APIs/Data Structures

- Re-exported key: `AscribeUserType<'tcx>`.
- `QueryTypeOp` implementation for `AscribeUserType`:
  - `QueryResponse = ()`
  - no fast path
  - old-solver query calls `tcx.type_op_ascribe_user_type`
  - next-solver local path calls `type_op_ascribe_user_type_with_span`
- `type_op_ascribe_user_type_with_span` is the core local implementation.
- Helpers:
  - `relate_mir_and_user_ty`
  - `relate_mir_and_user_args`

## Control Flow

`type_op_ascribe_user_type_with_span` destructures the key into `mir_ty` and `user_ty`. For `UserTypeKind::Ty`, it registers well-formedness of the user type, normalizes it, and equates it with the MIR type. For `UserTypeKind::TypeOf`, it relates the MIR type to the `type_of(def_id)` instantiated with user args, then proves the predicates and generic-arg well-formedness associated with that definition.

For inherent associated consts whose user args are `[SelfTy, GAT_args...]`, `relate_mir_and_user_args` infers impl args by equating the impl self type with the user-provided self type, then rebases the GAT args onto the inferred impl args before instantiating `type_of(def_id)`.

After the core relation succeeds, the operation registers extra bounds attached to user types, including bounds arising from `impl Trait` in bindings.

## Dependencies

- Uses `ObligationCtxt` normalization, equality, and obligation registration.
- Uses rustc-middle `UserTypeKind`, `UserArgs`, `UserSelfTy`, `ParamEnvAnd`, and `Unnormalized`.
- Uses `ObligationCauseCode::AscribeUserTypeProvePredicate` for diagnostics.
- Uses tcx queries `type_of`, `predicates_of`, `def_kind`, and item parent lookups.

## Integration Points

- Invoked through the NLL type-op framework in `type_op/mod.rs`.
- Old-solver canonical provider lives behind `tcx.type_op_ascribe_user_type`.
- Borrowck diagnostics can call `type_op_ascribe_user_type_with_span` directly to improve higher-ranked type-bound error spans.
- User type ascription interacts with item predicates, generic argument WF checks, and optional user self type verification.

## Risks

- The inherent associated const argument rebase is special-case logic; mistakes can mismatch impl args and GAT args.
- Proving only the instantiated item type is not enough for all items, so the explicit generic-arg WF loop is required for cases such as associated consts.
- Span replacement must preserve useful diagnostics without assigning obligations to unrelated locations.
- The operation has no fast path, so canonicalization and obligation generation costs matter on hot borrowck paths.

## Test/Build Signals

- NLL user type annotation tests and HRTB diagnostic tests exercise this operation.
- Inherent associated const tests with user-provided self types signal the argument rebasing path.
- Tests involving `impl Trait` in bindings exercise `user_ty.bounds`.
- Predicate and WF diagnostics should point at the ascription span or the predicate span depending on whether a concrete span was provided.
