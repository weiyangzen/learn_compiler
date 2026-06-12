# Research: sources/rust/src/tools/rust-analyzer/lib/smol_str/src/serde.rs

## Purpose
Adds optional serde serialization and deserialization for `SmolStr`.

## Important APIs/data structures
Implements `serde::Serialize` by serializing `self.as_str()`. Implements `serde::Deserialize` with a custom `Visitor` that accepts str, borrowed str, owned string, bytes, borrowed bytes, and byte buffers when they are valid UTF-8.

## Control flow
Deserialization routes through `deserializer.deserialize_str(SmolStrVisitor)`. Visitor methods convert valid textual forms to `SmolStr::from`; invalid byte sequences return serde invalid value errors.

## Dependencies
Uses `serde_core` as `serde`, `alloc::{String, Vec}`, core formatting, and crate-local `SmolStr`.

## Integration points
Compiled under the `serde` feature from `src/lib.rs`. The crate manifest forwards `std` support to `serde_core` when the default feature is active.

## Risks
Byte deserialization accepts byte-oriented formats only if they provide valid UTF-8. The implementation always creates owned `SmolStr` and does not preserve borrowing beyond possible static/inline optimizations.

## Test/build signals
Feature-gated tests in `tests/test.rs` cover JSON strings, readers, structs, maps, and vectors. Run with `cargo test --features serde`.
