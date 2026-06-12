# Research: sources/rust/library/core/src/ascii.rs

## Purpose

`ascii.rs` provides top-level ASCII character and escaping utilities for `core`. Its main stable API is `escape_default(u8)`, which returns an iterator over a C-family-compatible escaped byte representation. It also declares and re-exports the unstable `ascii::Char` type from `ascii/ascii_char.rs`.

## Important APIs and Data Structures

- `mod ascii_char` contains the unstable ASCII character enum.
- `pub use ascii_char::AsciiChar as Char` exposes the unstable `ascii::Char` alias.
- `pub struct EscapeDefault(EscapeIterInner<4, AlwaysEscaped>)` is a lazy iterator over escaped bytes.
- `escape_default(c: u8) -> EscapeDefault` constructs the iterator.
- `EscapeDefault::new` uses `EscapeIterInner::ascii`; `EscapeDefault::empty` creates an empty iterator for internal use.
- Iterator impls provide forward and backward iteration, exact size, fused behavior, `count`, `last`, `advance_by`, and `advance_back_by`.
- `Display` delegates to the inner escape iterator; `Debug` reports a non-exhaustive struct.

## Control Flow

Calling `escape_default` wraps the byte in an `EscapeDefault` whose inner state encodes either a one-byte printable representation, a two-byte short escape, or a four-byte hex escape. Iteration then delegates directly to `EscapeIterInner`, so `size_hint`, `len`, `count`, and double-ended iteration reflect the remaining encoded bytes. Formatting reuses the same inner iterator representation rather than duplicating escape rules.

## Dependencies

The file depends on `crate::escape::{AlwaysEscaped, EscapeIterInner}` for escape state, `fmt` for display/debug output, `FusedIterator` for iterator marking, and `NonZero` for advance residuals. Its `ascii_char` child module depends back on `escape_default` for `AsciiChar::escape_ascii`.

## Integration Points

The module is the public `core::ascii` namespace. `ByteStr` debug formatting uses byte `escape_ascii` behavior that is closely related to this escaping policy, and `AsciiChar` exposes `escape_ascii` by calling this module's `escape_default`. Consumers rely on the documented escape choices for byte and character literals.

## Risks

The observable escape policy is stable for `escape_default`, so changing the mapping for tabs, newlines, quotes, backslashes, printable ASCII, or hex escapes would be a compatibility break. Iterator length must exactly match remaining output because `ExactSizeIterator` is implemented. Double-ended iteration and `advance_by` must preserve the same sequence as repeated `next` calls.

## Test and Build Signals

Useful signals include tests for every documented escape case, exact iterator lengths, `next_back`, `last`, `count`, `advance_by`, `advance_back_by`, `Display`, `Debug`, and fused behavior after exhaustion. Build signals include successful compilation of the unstable `ascii_char` re-export and stable `core_ascii` APIs.
