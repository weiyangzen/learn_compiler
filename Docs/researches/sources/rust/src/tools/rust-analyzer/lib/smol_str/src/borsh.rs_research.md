# Research: sources/rust/src/tools/rust-analyzer/lib/smol_str/src/borsh.rs

## Purpose
Adds optional Borsh serialization and deserialization support for `SmolStr`.

## Important APIs/data structures
Implements `BorshSerialize` by delegating to `&str`. Implements `BorshDeserialize` by reading a `u32` length, using inline storage when `len <= INLINE_CAP`, and otherwise reading a byte vector and converting it to `String`/`SmolStr`.

## Control flow
Deserialization first reads the length. Inline paths fill a fixed `[u8; INLINE_CAP]`, validate UTF-8, and construct `Repr::Inline`. Heap paths use Borsh's `u8::vec_from_reader`, validate UTF-8 with `String::from_utf8`, then call `SmolStr::from`.

## Dependencies
Uses crate-private `Repr`, `INLINE_CAP`, and `InlineSize`, plus `alloc::string`, `borsh::{BorshDeserialize, BorshSerialize}`, and Borsh IO traits.

## Integration points
Compiled only under the `borsh` feature from `src/lib.rs`. Tests in `tests/test.rs` cover stack, heap, and invalid UTF-8 deserialization when `borsh` and `std` are enabled.

## Risks
The inline path transmutes a u8 to `InlineSize`; safety depends on the preceding `len <= INLINE_CAP` guard. Deserializing arbitrary large lengths relies on Borsh vector allocation behavior and can allocate heavily.

## Test/build signals
Run `cargo test --features borsh` or the combined feature test set. Invalid UTF-8 tests are important because unsafe construction can produce malformed strings in test inputs.
