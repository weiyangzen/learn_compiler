# Research: sources/rust/compiler/rustc_data_structures/src/tagged_ptr/tests.rs

## Purpose

This test module verifies the public contract of `TaggedRef`: storing a tag with a pointer, recovering both components, changing the tag, and hashing as the semantic `(pointer, tag)` pair.

## Important APIs/Data Structures

`Tag2` is a four-value test tag implementing unsafe `Tag` with `BITS = 2`. It also implements `StableHash` by hashing its discriminant as `u8`. Tests use `TaggedRef::new`, `tag`, `set_tag`, `pointer`, `Deref`, and `StableHasher`.

## Control Flow

`smoke` creates a `TaggedRef` to a `u32`, checks tag and pointee access, copies the reference, mutates the original tag, and verifies the copy still sees the old packed tag while both references target the same address. `stable_hash_hashes_as_tuple` hashes a `TaggedRef` and compares it to hashing `(&12, Tag2::B11)`.

## Dependencies

The file imports `super::*`, `std::ptr`, `rustc_hashes::Hash128`, and stable hashing support from `crate::stable_hash`.

## Integration Points

The tests are included by `#[cfg(test)] mod tests` in `tagged_ptr.rs`, so they validate the internal packing helpers as part of the `rustc_data_structures` crate test suite.

## Risks

The compile-fail snippet references an older-looking explicit generic form and is guarded by a constant plus `#[cfg(not(miri))]`; if the doctest harness expectations change, this may stop checking the alignment failure as intended. Runtime tests use `u32`, whose alignment supplies exactly enough low bits for `Tag2`.

## Test/Build Signals

Passing tests signal that basic packing, copying, tag mutation, pointer recovery, and stable hashing still match the API contract. Additional useful signals would include wide pointers, zero-sized pointees where applicable, and more tag widths.
