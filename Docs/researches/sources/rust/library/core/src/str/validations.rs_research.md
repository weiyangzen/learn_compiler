# Research: sources/rust/library/core/src/str/validations.rs

## Purpose

`validations.rs` contains UTF-8 validation and decoding internals for `core::str`. It provides byte-level helpers for decoding UTF-8 code points, validates byte slices into either success or a precise `Utf8Error`, accelerates ASCII-heavy validation, and exposes the UTF-8 character-width table used by other string internals.

## Important APIs and Data Structures

- `utf8_first_byte(byte, width)`: extracts the initial code point bits from a leading UTF-8 byte.
- `utf8_acc_cont_byte(ch, byte)`: shifts an accumulated code point and adds the low six bits from a continuation byte.
- `utf8_is_cont_byte(byte)`: checks whether a byte has UTF-8 continuation-byte shape.
- `next_code_point`: unsafe forward decoder over an iterator of byte references, assuming valid UTF-8-like input.
- `next_code_point_reverse`: unsafe reverse decoder over a double-ended byte iterator, also assuming valid UTF-8-like input.
- `NONASCII_MASK` and `contains_nonascii`: word-sized ASCII scan helpers.
- `run_utf8_validation`: const-capable validator that returns `Ok(())` or `Utf8Error { valid_up_to, error_len }`.
- `UTF8_CHAR_WIDTH`: 256-entry table mapping each possible leading byte to 0, 1, 2, 3, or 4 bytes according to UTF-8 syntax.
- `utf8_char_width`: public unstable accessor for the width table.
- `CONT_MASK`: mask for the payload bits of continuation bytes.

## Control Flow

Forward decoding reads one byte. ASCII bytes return immediately; multibyte sequences use the leading byte width to initialize an accumulator, then consume required continuation bytes with unchecked unwraps under the caller's safety promise. Reverse decoding starts from the last byte, walks backward through continuation bytes as needed, reconstructs the leading-byte payload, and accumulates the final code point.

Validation walks the input by byte index. On a non-ASCII first byte, it looks up the expected width and applies RFC 3629 byte-range rules: two-byte sequences require a valid continuation; three-byte sequences enforce the `E0`, `ED`, and generic ranges to reject overlong and surrogate encodings; four-byte sequences enforce the `F0` through `F4` ranges to reject overlong and out-of-range scalar values. The `next!` macro advances and reports `error_len: None` for unexpected end of input. Other invalid sequences report `Some(n)` where `n` is the number of bytes in the malformed prefix.

On ASCII bytes, the validator attempts a fast path. At runtime it uses `align_offset` via `const_eval_select` to determine whether word-sized aligned reads are available; at compile time it uses a fallback sentinel so behavior remains const-friendly. When aligned, it scans two `usize` words per loop and breaks only when a non-ASCII byte is detected, then advances byte-by-byte through any remaining ASCII. Unaligned or const fallback paths advance one ASCII byte at a time.

## Dependencies

The file depends on `Utf8Error` from the parent `str` module and `const_eval_select` for selecting runtime pointer-alignment logic versus const-evaluation fallback. It uses core primitives such as `usize::repeat_u8`, pointer alignment information, and slice indexing. It is otherwise self-contained byte logic and does not call out to higher-level Unicode tables.

## Integration Points

`run_utf8_validation` is the validation core behind safe byte-to-`str` conversions re-exported in `mod.rs` through the conversion submodule. `next_code_point` is re-exported as an unstable string internal and is used by string/char iteration code to decode scalar values from known-valid UTF-8. `next_code_point_reverse` supports reverse character iteration inside the string module. `utf8_char_width` is re-exported for internal consumers that need first-byte width classification.

## Risks

The unsafe decoders rely completely on callers providing valid UTF-8-like input with enough continuation bytes; misuse can make unchecked unwraps invalid. Validation correctness is security- and safety-sensitive because accepting invalid UTF-8 would break the `str` invariant, while imprecise errors would affect public `Utf8Error` behavior. The ASCII fast path uses aligned word reads and must maintain bounds and alignment guarantees. Const and runtime paths must remain behaviorally identical despite different alignment handling. RFC 3629 edge cases around overlong encodings, surrogate ranges, truncated input, and bytes above `F4` are high-risk areas.

## Test and Build Signals

Build signals include successful const evaluation of validation paths and normal runtime builds on different pointer widths and alignments. Test signals should cover pure ASCII inputs, aligned and unaligned ASCII-heavy buffers, every valid UTF-8 width, truncated two/three/four-byte sequences, invalid continuation bytes, overlong sequences, surrogate byte ranges, code points above `U+10FFFF`, reverse decoding of multibyte characters, and exact `Utf8Error.valid_up_to` plus `error_len` values.
