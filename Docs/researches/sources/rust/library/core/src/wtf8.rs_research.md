# Research: sources/rust/library/core/src/wtf8.rs

## Purpose

This file implements internal WTF-8 support: a UTF-8-compatible encoding that can also represent unpaired UTF-16 surrogate code points. It is used for platform string internals such as `OsStr` on systems where lossless ill-formed UTF-16 handling is needed.

## Important APIs and Data Structures

- `CodePoint` wraps `CodePointInner` and represents any Unicode code point from `U+0000` to `U+10FFFF`, including surrogates.
- `Wtf8` is a transparent borrowed wrapper around `[u8]` that is assumed to be well-formed WTF-8.
- `Wtf8CodePoints` iterates decoded `CodePoint` values.
- `EncodeWide` converts WTF-8 into potentially ill-formed UTF-16 code units.
- `Utf8BoundaryError` distinguishes non-boundary, out-of-bounds, and between-surrogate boundary errors.
- Public/internal methods cover construction from `str`, unchecked byte wrapping, byte length, ASCII helpers, UTF-8 conversion, surrogate detection, slicing, and boundary checks.

## Control Flow

`CodePoint` constructors validate or trust code point ranges, and conversion to `char` rejects surrogates or substitutes replacement characters for lossy conversion. `Wtf8::from_str` safely reinterprets UTF-8 as WTF-8; byte constructors are unsafe and assume callers already validated WTF-8 well-formedness.

Formatting scans for surrogate byte sequences. `Debug` writes valid UTF-8 segments with debug escaping and emits unpaired surrogates as `\u{...}`. `Display` writes valid UTF-8 segments and substitutes replacement characters for surrogates. `next_surrogate`, `final_lead_surrogate`, and `initial_trail_surrogate` identify encoded surrogate halves. Indexing validates code point boundaries before constructing unchecked subslices.

`EncodeWide::next` emits one UTF-16 code unit at a time, storing the second half of a surrogate pair in `extra` when a code point encodes to two units.

## Dependencies

The file depends on `char` helpers including raw UTF-16 encoding and debug escaping, `CloneToUninit`, formatting traits, hashing, `FusedIterator`, `CodePointInner`, `str::next_code_point`, and slice/string primitives. It uses unsafe pointer casts because `Wtf8` is a transparent `[u8]` wrapper.

## Integration Points

The module is unstable and hidden because WTF-8 is an implementation detail. It integrates with OS string internals, hashing, formatting, UTF-16 conversion, ASCII operations, and slicing APIs that expose only boundaries acceptable for public platform string behavior.

## Risks

Unchecked byte constructors can create invalid `Wtf8` and make iteration, formatting, or slicing unsound. Boundary logic is subtle because WTF-8 allows surrogate boundaries internally, while public APIs may reject splits between surrogate code points. Formatting must avoid interpreting surrogate byte sequences as valid UTF-8. Hashing adds a `0xfe` marker to avoid collisions with related byte/string hash domains. `CloneToUninit` relies on transparent layout over `[u8]`.

## Test and Build Signals

Relevant tests include `coretests/tests/wtf8.rs`, formatting tests for surrogate-containing strings, UTF-16 round-trip tests, boundary panic tests, ASCII operation tests, hashing expectations, and iterator size-hint/debug behavior. Miri can help validate unchecked slicing and pointer-cast assumptions when supplied with valid inputs.
