# Research: sources/rust/library/core/src/escape.rs

## Purpose

`escape.rs` implements shared helper logic for escaping ASCII bytes and Unicode characters. It builds compact iterator state used by higher-level character/string escape APIs to yield escaped bytes or chars and to format the escape sequence.

## Important APIs and Data Structures

- `HEX_DIGITS` is the ASCII lowercase hexadecimal lookup table.
- `backslash`, `hex_escape`, `verbatim`, `escape_ascii`, and `escape_unicode` produce fixed-size ASCII buffers plus live ranges.
- `MaybeEscapedCharacter<N>` is a union storing either an escape sequence buffer or a literal `char`.
- Marker types `AlwaysEscaped` and `MaybeEscaped` distinguish iterator states that are guaranteed ASCII escape sequences from states that may store a literal char.
- `EscapeIterInner<N, ESCAPING>` stores the union, a live `Range<u8>`, and a marker `PhantomData`.
- Public-in-crate constructors include `backslash`, `ascii`, `unicode`, `empty`, and `MaybeEscaped::printable`.
- Iterator-like methods include `len`, `advance_by`, `advance_back_by`, `next`, and `next_back`, plus `Display` and `Debug` impls.

## Control Flow

ASCII escaping selects among short backslash escapes (`\t`, `\r`, `\n`, backslash, quote), hex escapes for controls and non-ASCII bytes, and verbatim printable ASCII. In size-optimized builds it uses a direct match; otherwise it uses a 256-entry const lookup table whose high bit marks escaped output and whose zero payload marks hex escaping.

Unicode escaping constructs a `\u{...}` sequence into a fixed buffer and computes the first live index so leading zero nybbles are skipped. `EscapeIterInner::new` records a buffer and live range for escaped data. `MaybeEscaped::printable` is the only constructor that stores the union's literal `char` variant, using `alive.end > LITERAL_ESCAPE_START` as the discriminant encoded in the range. `next` methods advance the range and return either bytes for always-escaped data or chars for maybe-escaped data. Formatting writes either the literal char or an unchecked ASCII string slice from the live range.

## Dependencies

The file depends on `crate::ascii`, `crate::fmt::{self, Write}`, `crate::marker::PhantomData`, `crate::num::NonZero`, and `crate::ops::Range`. It relies on `ascii::Char` invariants, `Range` iteration/advance helpers, and `fmt` traits.

## Integration Points

This is a private core helper used by higher-level escape iterators for characters and strings. Its generic `N` buffer size and marker types let callers choose byte-oriented always-escaped iterators or char-oriented maybe-escaped iterators without duplicating formatting logic.

## Risks

The union has no explicit tag; correctness depends on the `alive` range invariant and the marker type. Unsafe reads of `literal`, unchecked indexing, and unchecked string conversion are sound only if constructors maintain those invariants. Const buffer size assertions must remain consistent with the longest escape (`\u{10ffff}` style length). The lookup-table fast path must stay equivalent to the match path under `optimize_for_size`. `advance_by` and `advance_back_by` must not let the live range escape valid bounds.

## Test/Build Signals

Build signals include both `optimize_for_size` and default cfg paths, const-evaluable constructors, and no violations of generic buffer assertions. Tests should cover control characters, quotes, backslash, printable ASCII, DEL/non-ASCII byte hex escaping, Unicode escaping with varied digit lengths, empty iterators, forward/backward advancement, `Display`/`Debug`, literal printable chars, and Miri checks for union and unchecked indexing invariants.
