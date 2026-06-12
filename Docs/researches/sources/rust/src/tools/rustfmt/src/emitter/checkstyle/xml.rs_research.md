# Research: sources/rust/src/tools/rustfmt/src/emitter/checkstyle/xml.rs

## Purpose

`emitter/checkstyle/xml.rs` provides a small display wrapper for escaping text inserted into Checkstyle XML attributes.

## Important APIs and Data Structures

- `XmlEscaped<'a>(&'a str)` is a display-only wrapper used by the checkstyle emitter.

## Control Flow

The `Display` implementation iterates over the wrapped string's characters and writes XML entities for `<`, `>`, `"`, `'`, and `&`. All other characters are passed through unchanged.

## Dependencies

The module depends only on `std::fmt::{self, Display}`. It is private to the checkstyle emitter module.

## Integration Points

`checkstyle.rs` wraps formatted expected lines in `XmlEscaped` before inserting them into the `message` attribute of `<error>` elements.

## Risks

The wrapper escapes message text but does not handle every XML context automatically; callers must use it consistently for attribute or text content that may contain special characters. File names in the parent checkstyle file are not wrapped by this helper.

## Test/Build Signals

Unit tests verify escaping of all five XML-special characters, mixed strings, and pass-through behavior for other Unicode content.
