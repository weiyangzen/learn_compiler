# Research: sources/rust/compiler/rustc_codegen_ssa/src/back/rmeta_link.rs

## Purpose
`rmeta_link.rs` defines a small late-link metadata payload for rlibs. The payload records which archive members are Rust object files and can be extended with other data needed when building or linking rlibs.

## Important APIs/Data Structures
- `FILENAME` is `lib.rmeta-link`, the archive member name.
- `SECTION` is `.rmeta-link`, the object section that carries the payload.
- `RmetaLink` currently stores `rust_object_files: Vec<String>`.
- `RmetaLink::encode()` serializes the vector with `rustc_serialize` and appends `MAGIC_END_BYTES`.
- `RmetaLink::decode()` deserializes the vector from a byte slice into an `RmetaLink`.
- `read()` searches an already parsed archive for `FILENAME`, extracts `SECTION`, and decodes it.
- `read_from_data()` parses an archive from raw bytes and delegates to `read()`.

## Control Flow
Writers create an `RmetaLink`, call `encode()`, and place the bytes in a `.rmeta-link` section of the `lib.rmeta-link` archive member. Readers iterate archive members, find the expected member name, read its data from the full archive byte slice, use `metadata::search_for_section()` to locate the section, and decode the payload. Any parse, lookup, or decode failure returns `None`.

## Dependencies
- `object::read::archive::ArchiveFile` for archive traversal and member data extraction.
- `rustc_serialize` opaque `MemEncoder` and `MemDecoder` for binary encoding.
- `MAGIC_END_BYTES` for rustc serialized payload termination.
- `super::metadata::search_for_section()` for section lookup with object-format fallback behavior.

## Integration Points
- Rlib construction/linking code can use this metadata to distinguish Rust object members from other archive entries.
- The file intentionally supports callers whose `ArchiveFile` comes from a different `object` crate version through `read_from_data()`.
- Shares metadata-object section conventions with `metadata.rs`.

## Risks
- `decode()` does not explicitly validate `MAGIC_END_BYTES`; it relies on decoder behavior and successful vector decoding.
- `read()` returns `None` on the first malformed archive/member/section operation, so corrupt late metadata is indistinguishable from absent metadata to callers.
- The format currently stores only strings; future expansion needs compatibility handling if old rustc versions encounter new payload shapes.
- Archive member name and section name must remain synchronized with the writer.

## Test/Build Signals
- Build coverage requires successful serialization/deserialization with `rustc_serialize`.
- Rlib integration tests should verify that archives containing `lib.rmeta-link` can be read and that missing metadata gracefully returns `None`.
- Cross-version or mixed-`object`-crate callers should exercise `read_from_data()`.
