# Research: sources/rust/library/core/src/hash/mod.rs

## Purpose

`hash/mod.rs` defines core generic hashing traits and primitive implementations. It provides `Hash`, `Hasher`, `BuildHasher`, `BuildHasherDefault`, the derive macro re-export, and built-in `Hash` impls for primitive, slice, reference, pointer, and tuple types.

## Important APIs and Data Structures

- `Hash` defines `hash` and default `hash_slice`.
- `Hasher` defines `finish`, `write`, typed `write_*` helpers, and unstable prefix-free helpers `write_length_prefix` and `write_str`.
- `BuildHasher` creates hasher instances and provides `hash_one`.
- `BuildHasherDefault<H>` is a zero-sized builder for `Default + Hasher` types.
- Built-in impls cover integers, bool, char, str, never, tuples up to 12 elements, slices, references, and raw pointers.
- Re-exports include deprecated `SipHasher`, unstable `SipHasher13`, and the builtin derive macro `Hash`.

## Control Flow

User `Hash` impls feed a deterministic sequence of values into a `Hasher`. Default typed hasher methods encode integers as native-endian bytes. Slice hashing writes a length prefix before hashing elements. Primitive numeric `hash_slice` writes the raw byte representation of the whole slice. `BuildHasherDefault` creates fresh default hasher instances on demand.

## Dependencies

The module depends on `crate::fmt`, `crate::marker`, `crate::slice`, pointer metadata APIs, and the sibling `sip` module. It also uses compiler builtin macro support for `#[derive(Hash)]`.

## Integration Points

This is the core trait layer used by `std::collections`, derived `Hash` implementations, pointer hashing, string/slice hashing, and `DefaultHasher`-style builders in `std`.

## Risks

`Hash` and `Eq` consistency is a logic requirement for hash tables. Prefix-freedom is subtle, especially for sequences and strings. Hash byte streams are explicitly non-portable across endianness, sizes, and versions. Raw slice hashing for primitives relies on no padding and valid byte reinterpretation.

## Test and Build Signals

Signals include derive macro compiletests, collection behavior tests, `Hash`/`Eq` consistency tests, prefix-collision tests for strings and slices, pointer metadata hashing checks, and builds on multiple endianness/word-size targets.
