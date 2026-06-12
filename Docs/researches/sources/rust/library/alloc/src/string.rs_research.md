# Research: sources/rust/library/alloc/src/string.rs

## Purpose

This file implements Rust's owned growable UTF-8 string type in `alloc`. `String` is a thin invariant-bearing wrapper around `Vec<u8>`: it owns heap bytes, exposes them as `str`, and preserves the rule that all safe construction and mutation leaves the buffer valid UTF-8. The file also defines UTF conversion errors, string formatting/conversion traits, owned iterators, and broad trait interoperability with `str`, `Box<str>`, `Cow<str>`, `Vec<u8>`, formatting, indexing, hashing, and collection extension.

## Important APIs and Data Structures

- `pub struct String { vec: Vec<u8> }` is the core data structure. Length and capacity are byte counts inherited from `Vec<u8>`.
- Error types:
  - `FromUtf8Error { bytes: Vec<u8>, error: Utf8Error }` preserves failed input bytes and the precise UTF-8 error.
  - `FromUtf16Error { kind: FromUtf16ErrorKind }`, with `LoneSurrogate` and `OddBytes`.
- Constructors and conversions:
  - `new`, `with_capacity`, `try_with_capacity`.
  - `from_utf8`, `from_utf8_lossy`, unstable `from_utf8_lossy_owned`.
  - `from_utf16`, `from_utf16_lossy`, unstable endian-specific UTF-16LE/BE variants.
  - `into_raw_parts`, unsafe `from_raw_parts`, unsafe `from_utf8_unchecked`, `into_bytes`, `as_str`, `as_mut_str`, unsafe `as_mut_vec`, `into_boxed_str`, and `leak`.
- Capacity and mutation methods: `reserve`, `reserve_exact`, `try_reserve`, `try_reserve_exact`, `shrink_to_fit`, `shrink_to`, `push_str`, `push`, `extend_from_within`, `truncate`, `pop`, `remove`, unstable `remove_matches`, `retain`, `insert`, `insert_str`, `split_off`, `clear`, `drain`, `replace_range`, unstable `replace_first`, and unstable `replace_last`.
- Trait impl families:
  - `Clone`, `Default`, `Display`, `Debug`, `Hash`, `Add<&str>`, `AddAssign<&str>`, `Deref<Target = str>`, `DerefMut`, `Index`, `IndexMut`, `FromStr`.
  - `FromIterator` and `Extend` for chars, `&char`, `&str`, `String`, `Box<str>`, `Cow<str>`, and unstable ASCII chars.
  - `From`/`TryFrom` conversions among `String`, `&str`, `&mut str`, `&String`, `Box<str>`, `Cow<str>`, `Vec<u8>`, and `char`.
  - `fmt::Write for String`.
- `ToString` is defined here and blanket-implemented for `Display` values through `SpecToString`, with specializations for strings, chars, bools, integers, `fmt::Arguments`, and ASCII chars.
- `IntoChars` owns a `vec::IntoIter<u8>` and yields Unicode scalar values while preserving access to the remaining substring.
- `Drain<'a>` owns a character iterator over a selected range and removes the byte range from the original string in `Drop`.

## Control Flow

Safe byte-to-string construction validates first. `from_utf8` calls `str::from_utf8(&vec)` and either wraps the existing vector or returns `FromUtf8Error` containing both the bytes and validation error. Lossy UTF-8 conversion walks `utf8_chunks`, returns a borrowed `Cow` when the entire input is valid, and otherwise builds a new `String` with replacement characters inserted for invalid chunks. UTF-16 conversion decodes through `char::decode_utf16`, returning errors on lone surrogates or replacing them for lossy forms. Endian-specific UTF-16 helpers validate even byte length, use aligned native-endian fast paths when possible, and otherwise decode two-byte chunks.

Safe string views are unchecked internally but guarded by the type invariant. `as_str` and `as_mut_str` call unchecked UTF-8 conversion over `vec.as_slice()` or `vec.as_mut_slice()`. Unsafe constructors and `as_mut_vec` expose ways to bypass validation, so their safety contracts require callers to maintain valid UTF-8 and correct allocator/raw-parts invariants.

Append and insertion methods reserve enough byte capacity, then write UTF-8 bytes directly. `push` encodes a `char` into spare capacity and updates length. `insert` and `insert_str` assert byte-index char boundaries, shift the tail with `ptr::copy`, copy/encode new bytes into the gap, and then set the new length. `remove`, `retain`, `remove_matches`, `replace_range`, and `drain` all operate on byte ranges that are verified or supplied by UTF-8-aware searchers, then adjust the underlying vector.

Range-based methods use `slice::range` plus `is_char_boundary` assertions before touching bytes. `truncate` refuses to cut through a code point. `split_off` delegates to `Vec::split_off` after boundary validation and wraps the returned bytes unchecked. `replace_range` validates the range and uses `Vec::splice` with replacement bytes, preserving UTF-8 because both removed boundaries and inserted `&str` are valid.

`Drain` delays removal until `Drop`. The iterator yields chars from the original substring, and when dropped it calls `Vec::drain(start..end)` through `as_mut_vec` after rechecking stored bounds. Leaking a `Drain` intentionally skips removal, matching the documented leak caveat. `IntoChars` consumes the string into a byte iterator, computes char boundaries from `as_str()`, and advances the byte iterator by each char's byte length from the front or back.

Trait implementations mostly delegate to `str` or `Vec<u8>`. Formatting writes append through `push_str`/`push`. `Add<&str>` consumes the left-hand string and appends into the same buffer. `ToString` uses a generic `Display` formatting fallback, but specializations avoid formatting overhead for common primitives and existing string-like values.

## Dependencies

- `crate::vec::{self, Vec}` is the backing storage and supplies allocation, raw parts, splicing, draining, extension, boxed-slice conversion, and byte iterators.
- `crate::str` supplies UTF-8 validation, unchecked conversion helpers, `Utf8Error`, char iterator types, `FromStr`, and boxed UTF-8 conversion.
- `crate::boxed::Box`, `crate::borrow::{Cow, ToOwned}`, `crate::collections::TryReserveError`, and `crate::alloc::Allocator` support owned conversions, clone-on-write conversions, fallible reservation, and allocator-generic boxed strings.
- `core` dependencies include formatting, hashing, ranges, pattern matching, UTF-16 decoding, pointer copying, slices, `Error`, `FusedIterator`, numeric formatting internals, and operator traits.
- `cfg(not(no_global_oom_handling))` gates most allocating constructors, mutators, conversions, and collection impls.

## Integration Points

- `str.rs` and this file form a pair: `str` methods allocate `String`, while `String` dereferences and indexes as `str`.
- `slice.rs` supplies range normalization and indexing traits used by `String` range APIs, plus raw mutable slice helpers used in `retain`.
- `Vec<u8>` interoperability is explicit through `into_bytes`, `From<String> for Vec<u8>`, `TryFrom<Vec<u8>> for String`, raw-parts methods, and unsafe `as_mut_vec`.
- Formatting macros and APIs depend on `fmt::Write for String` and `ToString`'s blanket `Display` impl.
- Pattern-based APIs integrate with `core::str::pattern` for `remove_matches`, `replace_first`, `replace_last`, and `Pattern for &String`.
- `Box<str>` and `Cow<str>` conversions make `String` the owned representation for borrowed/boxed text throughout `alloc`.

## Risks

- The central invariant is valid UTF-8. Unsafe constructors, raw-parts reconstruction, and `as_mut_vec` can violate it; many safe methods later use unchecked `str` conversion assuming it holds.
- Manual pointer movement and `set_len` in `push`, `insert`, `insert_str`, `remove`, `retain`, `push_str_slice`, and iterator conversions must not expose uninitialized bytes or split code points.
- Boundary checks are byte-based, not character-count based. Callers can panic by passing indices that are not UTF-8 char boundaries.
- `Drain` has documented leak-sensitive behavior: forgetting it can leave the original string partially unchanged instead of removing the selected range.
- Endian-specific UTF-16 decoding has separate paths for aligned native-endian slices and byte-chunk fallback; odd-byte handling and surrogate handling are correctness-sensitive.
- `ToString` panics if a `Display` implementation returns an error, relying on the fact that writing into `String` itself is infallible apart from allocation abort/panic behavior.
- Feature-gated and specialization-heavy code paths can diverge under `optimize_for_size`, `ascii_char`, `string_into_chars`, and `no_global_oom_handling`.

## Test/Build Signals

- Rustdoc examples cover most public behavior: UTF-8/UTF-16 conversion, capacity management, append/insert/remove/retain, draining, replacement, boxed/leaked conversions, collection extension, formatting, and iterator behavior.
- UTF-8 tests should cover valid input, invalid input with byte recovery, lossy replacement, unsafe unchecked construction contracts, char-boundary panics, and raw-parts round trips.
- Mutation tests should stress multibyte characters for `truncate`, `remove`, `insert`, `split_off`, `replace_range`, `retain`, `drain`, and `extend_from_within`.
- Iterator tests should cover `IntoChars::as_str`, `into_string`, forward/backward iteration, and `Drain` drop semantics.
- Build signals include stable/unstable attributes, lang item `#[lang = "String"]`, specialization (`SpecExtendStr`, `SpecToString`), `cfg(not(no_global_oom_handling))`, `cfg(feature = "optimize_for_size")`, and const-stability annotations.
