# Research: sources/rust/library/alloc/src/bstr.rs

## Purpose

This file supplies `alloc`-backed byte string support for unstable `bstr`: it reexports borrowed `ByteStr` from `core::bstr` and defines owned `ByteString` as a transparent `Vec<u8>` wrapper. It adds formatting, borrowing, indexing, comparisons, conversions, `Cow`, `Box`, `Rc`, and `Arc` integration for byte strings that may not be valid UTF-8.

## Important APIs/data structures

- `pub struct ByteString(pub Vec<u8>)` is `repr(transparent)` and derives `Clone`.
- Internal helpers `as_bytes`, `as_bytestr`, and `as_mut_bytestr` convert the owned vector to byte slices or `ByteStr`.
- `Deref<Target = Vec<u8>>`, `DerefMut`, and unsafe `DerefPure` expose vector operations.
- `Debug` and `Display` delegate to `ByteStr`.
- `AsRef`, `AsMut`, `Borrow`, and `BorrowMut` support `[u8]` and `ByteStr`.
- `FromIterator` builds `ByteString` from chars, bytes, string slices, byte slices, `ByteStr`, and other `ByteString` values.
- `Index` and `IndexMut` support byte indexing plus range indexing returning `ByteStr`.
- Equality and ordering use imported macros from `core::bstr` plus a local `impl_partial_eq_ord_cow` macro for `Cow`.
- `ToOwned for ByteStr` returns `ByteString`.
- `TryFrom<ByteString> for String`, `TryFrom<&ByteString> for &str`, and `TryFrom<&ByteStr> for String` validate UTF-8.
- Box/Rc/Arc conversions reinterpret `[u8]` allocations as `ByteStr` allocations.

## Control flow

Most methods are direct wrappers around the inner vector or delegated borrowed `ByteStr`. Collection from textual inputs first creates a `String` and takes its bytes; collection from byte-oriented inputs extends or appends a `Vec<u8>`. Range indexing indexes the vector first, then wraps the resulting byte slice as `ByteStr`. Owned-to-text conversion routes through UTF-8 validation, returning the standard UTF-8 error types on failure. Smart-pointer conversions consume the original pointer, cast its raw pointer to the transparent wrapper type, and reconstruct the target pointer type.

## Dependencies

The file depends on `core::bstr::ByteStr` and its comparison macros, `core` borrowing/indexing/formatting/hash traits, `crate::vec::Vec`, `crate::string::String`, `crate::borrow::{Cow, ToOwned}`, `crate::boxed::Box`, and conditionally `Rc` and `Arc`. The whole module is disabled under `no_global_oom_handling`.

## Integration points

`ByteString` is the owned counterpart for `ByteStr`, paralleling `String` and `str` while preserving arbitrary bytes. It integrates into collection, comparison, borrowing, `Cow`, boxed slice, reference-counted slice, and UTF-8 conversion workflows. The omitted impl comments document deliberate inference tradeoffs with `Vec<u8>`, `String`, and array/slice conversions.

## Risks

The raw smart-pointer casts rely on `ByteStr` being a transparent wrapper around `[u8]`. `Deref` to `Vec<u8>` exposes broad mutation APIs, so invariants must remain limited to "any bytes are valid." Comparison impls are intentionally incomplete in places to avoid inference failures; adding obvious impls could create ambiguity. UTF-8 conversion must not silently accept invalid bytes.

## Test/build signals

Tests should exercise display/debug escaping through `ByteStr`, range indexing and mutation, comparison combinations, `Cow` behavior, UTF-8 success/failure paths, and Box/Rc/Arc round trips. Build signals are the unstable `bstr` feature and cfg gates for `no_rc`, `no_sync`, atomics, and global OOM handling.
