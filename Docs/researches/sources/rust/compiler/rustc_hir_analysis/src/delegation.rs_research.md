# Research: sources/rust/compiler/rustc_hir_analysis/src/delegation.rs

## Purpose
`delegation.rs` supports function delegation by inheriting signatures, generic arguments, and predicates from a delegated function or trait method into the generated delegation item. It remaps generic parameter indices across caller/callee contexts, handles `Self` placement rules, lowers user-specified delegation generic arguments, and rejects unsupported delegation targets.

## Important APIs/Data Structures
- `ParamIndexRemapper` implements `TypeFolder` to rewrite type, lifetime, and const parameter indices according to a `RemapTable`.
- `FnKind` classifies functions as free, inherent impl associated, trait associated, or trait-impl associated.
- `SelfPositionKind` describes whether `Self` appears at index zero, after lifetime arguments, or not at all.
- `InheritanceKind` selects whether predicates/parameters are inherited with parent generics or only the callee's own generics.
- `create_mapping()` builds the old-to-new generic parameter index mapping for the delegated signature.
- `create_generic_args()` builds the instantiated generic argument list in the exact order expected by delegation lowering.
- `inherit_predicates_for_delegation_item()` returns remapped and instantiated predicates for a delegation item.
- `inherit_sig_for_delegation_item()` returns the inherited input and output types for the delegated item.
- `get_delegation_user_specified_args()` extracts parent and child generic arguments from delegation path segments.

## Control Flow
Delegation code first classifies the delegation item and signature target with `fn_kind()`. `create_self_position_kind()` decides how `Self` should be represented based on caller/callee kinds and whether a free function delegating to a trait method propagates an explicit self type. `create_mapping()` then walks callee parent lifetimes, callee own lifetimes, optional `Self`, parent type/const parameters, and own type/const parameters to map callee indices into delegation indices.

`create_generic_args()` starts from the delegation item's identity arguments, strips synthetic parameters, and adjusts the base argument set for special cases such as trait impls and inherent impls delegating to trait methods. It inserts user-provided parent and child generic arguments in lifetime-first order, handles propagated self type, and appends synthetic args at the end.

Predicate inheritance builds a `PredicatesCollector` with the remapper and argument list. Depending on `InheritanceKind`, it copies explicit predicates or all predicates from the callee and optionally its parent, filters `Self` trait predicates when an explicit self type replaces the `Self` parameter, remaps parameter indices, instantiates with the constructed args, and returns arena-allocated predicates.

Signature inheritance checks constraints first, currently rejecting C-variadic callees. If unsupported, it returns an all-error type list. Otherwise it remaps the callee function signature, instantiates with delegation args, and stores all input types plus output type.

## Dependencies
- Uses HIR `DelegationGenerics`, `PathSegment`, `HirId`, and delegation signature IDs.
- Uses `TyCtxt` queries for function signatures, generics, predicates, parent relationships, impl trait headers, type of enclosing impls, and HIR path nodes.
- Uses `ItemCtxt` and `HirTyLowerer` to lower explicit generic args and explicit self type syntax.
- Emits `DelegationSelfTypeNotSpecified` and `UnsupportedDelegation` diagnostics from `errors.rs`.

## Integration Points
- Collection queries for delegated items call `inherit_sig_for_delegation_item()` and `inherit_predicates_for_delegation_item()` to synthesize item metadata.
- The HIR lowering representation must provide `hir_opt_delegation_sig_id()` and `DelegationGenerics` fields matching the assumptions in this file.
- Trait and impl generics ordering must match `rustc_middle::ty::Generics` conventions because this code manually constructs generic arg order.
- Diagnostic structs in `errors.rs` define the user-facing errors for missing self type and unsupported delegation forms.

## Risks
- Generic argument ordering is fragile. Lifetimes, `Self`, parent generics, own generics, child args, and synthetic params all have positional meaning.
- `Self` handling differs for free-to-trait, trait-to-trait, inherent-to-trait, and trait-impl-to-trait delegation. New delegation forms need explicit matrix updates.
- Predicate filtering for propagated explicit self type relies on `Self` being parameter index zero.
- User-specified generic args can target parent or child segments independently; wrong slicing can instantiate predicates with shifted arguments.
- Unsupported combinations are currently guarded with `unreachable!()`, so HIR lowering must prevent invalid caller/callee pairs.

## Test/Build Signals
- Delegation feature tests should cover free functions, trait methods, trait impl methods, inherent impl methods, explicit self type propagation, and user-specified parent/child generic args.
- Predicate tests should verify where clauses, trait bounds, parent trait generics, and `Self: Trait` filtering.
- Signature tests should compare inherited input/output types after lifetime, type, and const generic remapping.
- Negative tests should verify C-variadic delegation rejection and missing self type diagnostics.
