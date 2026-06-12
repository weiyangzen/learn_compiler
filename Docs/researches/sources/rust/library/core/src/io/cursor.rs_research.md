# Research: sources/rust/library/core/src/io/cursor.rs

## Purpose
This file defines the core `Cursor<T>` type, an in-memory wrapper that stores a current byte position alongside an underlying buffer. In `core`, it provides the stable data structure and accessors used by `std::io::Cursor` trait implementations.

## Important APIs/data structures
`Cursor<T>` stores `inner: T` and `pos: u64`. Core methods include `new`, `into_inner`, `get_ref`, `get_mut`, `position`, `set_position`, and hidden `into_parts_mut` for libstd internals. For `T: AsRef<[u8]>`, `split` returns the byte slices before and after the current position. For `T: AsMut<[u8]>`, `split_mut` returns mutable slices. `Clone` clones the inner value and preserves the position.

## Control flow
Construction always starts at position zero regardless of existing buffer length. Accessors simply expose or update the stored fields. `split` and `split_mut` clamp `pos` to the slice length before calling `split_at`/`split_at_mut`, so positions past EOF produce an empty trailing slice instead of panicking.

## Dependencies
The file depends only on core traits like `AsRef`, `AsMut`, `Clone`, and derivable formatting/equality/default traits. Documentation links point to `std` traits (`Read`, `Write`, `Seek`) because the actual I/O trait implementations live outside this core file.

## Integration points
`core::io::mod` re-exports `Cursor` under `core_io`. `std::io` adds the concrete `Read`, `Write`, `Seek`, and buffering behavior for common backing stores, while `into_parts_mut` exposes internals for those implementations without making field names public API.

## Risks
Mutating the inner buffer through `get_mut` can invalidate assumptions held by higher-level I/O implementations about the current position. Large positions are allowed and are clamped only for split operations; other integrations must handle seeking and writing past the current buffer length. Because `Cursor::new` starts at zero, code that expects append behavior must set the position explicitly.

## Test/build signals
Relevant tests cover const construction/accessors, clone behavior, position setting, split/split_mut at beginning, middle, end, and past end, plus `std` I/O trait behavior layered on top. Build signals include stability-attribute checks and documentation examples compiled by rustdoc.
