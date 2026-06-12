# Research: sources/rustfmt/src/emitter/checkstyle/xml.rs

## Purpose
`xml.rs` provides the XML attribute/text escaping helper used by checkstyle output.

## Important APIs/data structures
`XmlEscaped<'a>(&'a str)` is a display wrapper. Its `Display` implementation replaces `<`, `>`, `"`, `'`, and `&` with XML entities and writes all other characters unchanged.

## Control flow
Formatting iterates over input chars and writes either the entity string or the original character to the formatter. Errors from each `write!` propagate through `fmt::Result`.

## Dependencies
The file depends only on `std::fmt::{self, Display}`.

## Integration points
`checkstyle.rs` wraps expected formatted lines in `XmlEscaped` when creating checkstyle error messages. Other XML attributes can use this wrapper if they need escaping.

## Risks
Escaping is correct for the five basic XML special characters, but the wrapper is only applied where callers remember to use it. It does not reject invalid XML scalar/control characters.

## Test/build signals
Inline tests verify escaping of all special characters, escaping inside mixed strings, and pass-through of other characters.
