# Research: sources/rust/src/librustdoc/display.rs

## Purpose
This file provides small formatting adapters used by rustdoc `Display` implementations. It avoids repeated allocation for joined displays, conditionally displays optional values, wraps content in delimiters, and preserves formatter options across nested display calls.

## Important APIs/data structures
- `Joined` extends iterators with `joined(sep, f)` for direct formatting into an existing `Formatter`.
- `MaybeDisplay` turns `Option<T: Display>` into a display value that emits either the contained value or nothing.
- `Wrapped<T>` stores prefix/suffix delimiters and can conditionally apply them with `when`, `wrap`, and `wrap_fn`.
- `AngleBracket` renders `<`/`>` either literally under alternate formatting or HTML-escaped as `&lt;`/`&gt;`.
- `WithOpts` captures `Formatter` options and reapplies them to another display value.

## Control flow
`Joined::joined` emits the first item without a separator, then emits separator/item pairs for the rest. `MaybeDisplay` closes over the option and formats only when present. `Wrapped` writes prefix, content, and suffix in order, with `when` substituting empty displays when disabled. `WithOpts::display` creates a formatter with captured formatting options before formatting the nested value.

## Dependencies
The file depends only on `std::fmt`, including `Formatter`, `Display`, `FormattingOptions`, and `fmt::from_fn`.

## Integration points
`clean/utils.rs` uses `Joined` to format pattern names and tuple/slice/or patterns. Other rustdoc rendering code can use `Wrapped` for HTML-safe angle brackets, parentheses, and square brackets without duplicating escaping logic. `WithOpts` is useful when a nested display must preserve alternate formatting.

## Risks
`AngleBracket` defaults to HTML escaping unless alternate formatting is requested, so callers must choose formatting mode deliberately. `Joined` consumes the iterator and can only be used once, which is its performance tradeoff. `WithOpts` depends on the formatter option API and could affect alternate/width/precision behavior if misapplied.

## Test/build signals
No local tests are present in this file. Build coverage comes from downstream formatter implementations and rustdoc output tests that compare rendered type and signature strings.
