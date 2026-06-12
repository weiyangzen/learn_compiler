# Research: sources/rust/src/tools/rust-analyzer/crates/ide-assists/src/handlers/raw_string.rs

## Purpose
Implements raw string conversion and delimiter adjustment assists: `make_raw_string`, `make_usual_string`, `add_hash`, and `remove_hash`.

## Important APIs/data structures
- `make_raw_string(acc, ctx)` converts regular string-like tokens into raw strings.
- `make_usual_string(acc, ctx)` converts raw strings into regular escaped strings.
- `add_hash(acc, ctx)` and `remove_hash(acc, ctx)` adjust raw string hash counts.
- `replace_literal(token, new, builder, ctx)` centralizes token replacement through a generated literal expression.
- `ast::AnyString` and `IsString` expose raw status, value decoding, raw prefix, and quote ranges.
- Utility helpers `required_hashes`, `string_prefix`, and `string_suffix` preserve valid delimiters, prefixes, and suffixes.

## Control flow
1. Each assist finds an `AnyString` token at the cursor and checks whether raw or non-raw form is appropriate.
2. Raw conversion decodes the string value, computes at least one required hash, preserves raw byte/string prefix and suffix, and builds `r#"... "#` style text.
3. Usual conversion decodes the raw value, escapes it with `escape_default`, removes the raw marker from the prefix, and preserves suffix.
4. `add_hash` inserts one `#` on both raw string delimiter sides.
5. `remove_hash` counts existing hashes and rejects removal if the current count is the minimum required by the internal text.
6. All assists call `replace_literal`, which creates a new literal via syntax factory and replaces only the token.

## Dependencies
- Depends on syntax string token parsing and value decoding.
- Depends on shared string delimiter utilities for hash safety and prefix/suffix extraction.
- Uses `SourceChangeBuilder` and `SyntaxEditor` for local token replacement.

## Integration points
- Registered under separate assist ids: `make_raw_string`, `make_usual_string`, `add_hash`, and `remove_hash`.
- Works inside macro calls because replacement happens at token level with the token parent as edit root.
- Integrates with snippet-independent source changes; no HIR is required.

## Risks
- Decoding failure makes conversion unavailable.
- Hash removal must avoid creating an invalid raw string when the content contains quote/hash sequences.
- Prefix and suffix preservation is sensitive for byte strings, C strings, and literal suffixes.
- `escape_default` changes visual spelling of escapes while preserving decoded value.

## Test/build signals
- Tests cover targets, conversion inside macros, raw hash increase/decrease, required-hash rejection, suffixes, prefixes, multiline strings, escaped quotes, and not-applicable cases.
- Build signal is syntax-level assist tests.
