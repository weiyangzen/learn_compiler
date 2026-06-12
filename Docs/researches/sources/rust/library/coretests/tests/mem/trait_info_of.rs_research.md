# Research: sources/rust/library/coretests/tests/mem/trait_info_of.rs

## Purpose
`trait_info_of.rs` tests `TypeId` trait-implementation metadata and vtable retrieval for dynamic trait construction.

## Important APIs/Data Structures
- `TypeId::of::<T>()` identifies concrete and trait object types.
- `trait_info_of::<dyn Trait>()` and `trait_info_of_trait_type_id(...)` query whether a concrete type implements a trait object target.
- Returned trait info exposes `get_vtable()`.
- `DynMetadata` is used to compare vtable metadata after transmutation.
- Local `Garlic` and `Blah` provide a concrete trait implementation.

## Control Flow
The first test checks positive and negative trait-info lookups, including `dyn Blah`, `dyn Blah + Send`, `dyn Sync`, and a mismatched trait ID. `test_dyn_creation` builds a raw `dyn Blah` pointer from a concrete `Garlic` pointer plus the queried vtable, then calls `get_truth()` through the trait object. It also verifies that lookup by trait type ID yields the same vtable metadata. The final tests reject non-trait type IDs and unsized slice trait-info queries.

## Dependencies
- Depends on `std::any::TypeId`, `std::ptr::DynMetadata`, `std::ptr::from_raw_parts`, and `crate::mem::transmute`.
- Uses unsafe pointer construction to validate vtable correctness.

## Integration Points
- Included by `mem.rs`.
- Exercises type metadata that bridges compile-time trait implementation knowledge to runtime trait object creation.
- Complements `type_info.rs` dynamic trait predicate tests.

## Risks
- Unsafe dynamic pointer creation is valid only if the vtable corresponds to the concrete value and trait object.
- A mismatch between trait IDs and vtables would be memory-unsafe, so these tests guard a high-risk metadata path.
- The DST test documents that `[i32]` implementing a trait should not currently produce usable trait info.

## Test/Build Signals
- Passing indicates trait lookup metadata can identify implementations and provide usable vtables.
- Failures point to regressions in trait-info metadata emission or vtable identity.
