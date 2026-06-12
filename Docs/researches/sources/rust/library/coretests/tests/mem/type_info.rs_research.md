# Research: sources/rust/library/coretests/tests/mem/type_info.rs

## Purpose
`type_info.rs` exercises the structured runtime type metadata returned by `std::mem::type_info::Type::of`.

## Important APIs/Data Structures
- `Type`, `TypeKind`, `TypeId`, `Generic`, `GenericType`, and `Const`.
- `offset_of!` validates field offsets against metadata offsets.
- `Any` and `DynTraitPredicate` are used for wide pointer and dynamic-trait metadata.
- Local test types cover arrays, slices, tuples, structs, unions, enums, primitives, references, raw pointers, and trait objects.

## Control Flow
Tests pattern-match `Type::of::<T>().kind` for each supported kind and assert expected metadata. Aggregate tests verify field names, offsets, `non_exhaustive` flags, variants, generics, const generic type IDs, and `TypeId::size()`. Primitive tests check bit widths and signedness. Reference and pointer tests check pointee IDs and mutability. Dynamic trait tests build expected predicate sets for auto traits, generic traits, associated type bindings, higher-ranked lifetimes, and combined `Send + Sync` trait objects.

## Dependencies
- Depends on `std::mem::type_info` and compiler-emitted type metadata.
- Uses `HashSet` to compare dynamic trait predicate sets without depending on ordering.
- Uses const blocks heavily, so metadata must be const-accessible.

## Integration Points
- Included by `mem.rs` as the main type-metadata coverage unit.
- Validates metadata consumed by reflection-like APIs, trait-info tests, and size/layout queries.
- Links compiler layout knowledge to library-visible descriptors.

## Risks
- Exact field names, variant names, generic ordering, and offset values are sensitive to metadata schema changes.
- Tuple layout is partly unstable, so the test limits tuple offset assumptions to small concrete checks.
- Predicate-set equality intentionally rejects duplicates and missing auto-trait predicates.

## Test/Build Signals
- Passing indicates `Type::of` produces coherent metadata across sized, unsized, generic, and dynamic trait types.
- Build failures usually indicate changes to the unstable `type_info` API or metadata representation.
