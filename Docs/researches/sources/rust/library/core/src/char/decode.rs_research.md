# Research: sources/rust/library/core/src/char/decode.rs

## Purpose

`char/decode.rs` implements the UTF-16 decoding iterator used by `char::decode_utf16`. It converts streams of `u16` code units into `Result<char, DecodeUtf16Error>`, preserving unpaired surrogates as recoverable errors.

## Important APIs/Data Structures

- `DecodeUtf16<I>` wraps an iterator of `u16` plus `buf: Option<u16>` for one-code-unit pushback.
- `DecodeUtf16Error` stores the unpaired surrogate code unit.
- `decode_utf16` constructs the iterator from any `IntoIterator<Item = u16>`.
- `Iterator for DecodeUtf16<I>` emits `Result<char, DecodeUtf16Error>`.
- `DecodeUtf16Error::unpaired_surrogate` exposes the offending `u16`.

## Control Flow

`next` first consumes a buffered code unit if present; otherwise it reads the underlying iterator. Non-surrogate values are converted directly with `char::from_u32_unchecked` because all non-surrogate `u16` values are valid scalar values. A trailing surrogate without a leading surrogate returns an error. A leading surrogate reads the next code unit: EOF returns an error, a non-trailing code unit is buffered for the following iteration and returns an error for the leading surrogate, and a valid trailing surrogate pair is combined into a supplementary-plane scalar value.

`size_hint` combines the underlying iterator hint with buffered state. It rounds the lower bound up for possible surrogate pairs and adjusts upper bounds with the buffered element when possible. `FusedIterator` is implemented when the wrapped iterator is fused.

## Dependencies

The file depends on core error and formatting traits, `FusedIterator`, `u16::is_utf16_surrogate`, and `char::from_u32_unchecked`.

## Integration Points

`decode_utf16` is re-exported through `char/mod.rs` and used by the inherent `char::decode_utf16` method in `char/methods.rs`. Consumers commonly pair errors with `char::REPLACEMENT_CHARACTER` or inspect `unpaired_surrogate`.

## Risks

Surrogate-pair handling must preserve stream order when a leading surrogate is followed by a non-trailing code unit; the pushback buffer is the key invariant. `size_hint` must remain conservative for arbitrary iterators. Unsafe conversion is sound only because the code explicitly excludes surrogate values or computes a valid supplementary scalar from a checked pair.

## Test/Build Signals

Doctests and integration tests should cover BMP code units, valid surrogate pairs, lone leading surrogates at EOF, lone trailing surrogates, leading surrogates followed by ordinary BMP values, repeated errors, size hints with and without buffered values, and fused behavior when the input iterator is fused.
