# Research: sources/rust/compiler/rustc_ty_utils/src/representability.rs

## Purpose

`representability.rs` checks whether ADTs and fields are finitely representable. It prevents infinitely sized recursive types and computes which generic type parameters are actually present in the runtime representation of an ADT.

## Important APIs and Data Structures

- `provide` installs `check_representability`, `check_representability_adt_ty`, and `params_in_repr`.
- `check_representability` dispatches over ADTs and fields.
- `check_representability_ty` recursively inspects field types.
- `check_representability_adt_ty` is a separate query to break diagnostic-sensitive cycles.
- `params_in_repr` returns a `DenseBitSet<u32>` of generic parameter indices used in representation.

## Control Flow

For structs, unions, and enums, `check_representability` recursively checks every field. For fields, it checks the field type. Type checking descends through ADTs, arrays, and tuples. ADT references use the separate `check_representability_adt_ty` query: local ADT definitions are checked, then only generic arguments whose corresponding parameters appear in representation are recursively checked.

`params_in_repr` traverses each field type and marks type parameters that contribute to runtime representation, following nested ADTs only through their own representation-relevant parameters.

## Dependencies

The module depends on `TyCtxt` ADT/type queries, `DefKind`, `DenseBitSet`, local def ids, and the query system's cycle behavior.

## Integration Points

Representability is forced from sizedness computation in `ty.rs` and can be required anywhere the compiler must reject infinitely sized ADTs before computing layout or sizedness constraints.

## Risks

The separation between `check_representability` and `check_representability_adt_ty` is subtle and exists to improve cycle diagnostics. Calling the wrong query at the wrong point can turn a useful infinite-size report into a query cycle or panic. `params_in_repr` assumes the ADT item is representable enough to inspect.

## Test and Build Signals

Signals include tests for directly and indirectly recursive structs/enums, generic recursion through representation-relevant parameters, phantom or non-represented parameters, arrays/tuples containing recursive types, and diagnostics that identify the culpable field.
