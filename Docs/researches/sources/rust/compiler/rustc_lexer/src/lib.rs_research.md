# Research: sources/rust/compiler/rustc_lexer/src/lib.rs

## Purpose

This file implements the low-level Rust lexer. It converts a source `&str` into simple `Token { kind, len }` values without rustc spans, interning, or emitted diagnostics. Tokens carry structural error flags such as unterminated comments/strings, invalid raw-string delimiter counts, invalid identifiers, frontmatter validity, and numeric literal emptiness for later parser/diagnostic layers.

## Important APIs/Data Structures

- `Token` stores `TokenKind` and byte length.
- `TokenKind` covers comments, whitespace, frontmatter, identifiers, raw identifiers/lifetimes, unknown prefixes, guarded string prefixes, literals, lifetime tokens, punctuation, unknown tokens, and EOF.
- `LiteralKind` classifies integer/float/char/byte/string/raw string variants and records termination or delimiter status.
- `RawStrError`, `GuardedStr`, `Base`, `DocStyle`, and `FrontmatterAllowed` represent lexer-side details needed by parser diagnostics.
- `strip_shebang`, `validate_raw_str`, `tokenize`, `is_whitespace`, `is_horizontal_whitespace`, `is_id_start`, `is_id_continue`, and `is_ident` are the public helper API.
- `Cursor` is the scanner with `first`, `second`, `third`, `bump`, `eat_while`, `eat_until`, `advance_token`, and specialized token routines.

## Control Flow

`tokenize` creates a `Cursor` and repeatedly calls `advance_token` until EOF. `advance_token` consumes one leading character, dispatches on it, scans the rest of the token with specialized methods, creates a `Token`, then resets the cursor's token-relative position. Frontmatter is allowed only at the beginning of full-document tokenization and is disabled after the first non-whitespace token.

The lexer handles comments via `line_comment` and recursive-depth `block_comment`; identifiers via Unicode XID helpers plus emoji recovery; strings via single-, double-, raw-, byte-, and C-string scanners; numbers via base-prefix and float-exponent parsing; lifetimes versus char literals through lookahead; guarded strings through a separate public cursor method for edition-sensitive parser logic; and raw strings through validation that records possible terminator offsets and too-many-delimiter errors.

## Dependencies

It depends only on `std::str::Chars`, `memchr` for fast scanning to a byte, `unicode-ident` for XID identifier properties, and `unicode-properties` for emoji detection. A compile-time const check enforces matching Unicode versions between the two Unicode crates.

## Integration Points

`rustc_parse::lexer` consumes this raw token stream and enriches it into parser tokens with spans, editions, diagnostics, and interning. `strip_shebang` is intended to be run before full-document tokenization, and frontmatter mode is explicitly documented for whole files versus slices. `validate_raw_str` gives later diagnostics more precise errors for raw strings that were tokenized with `n_hashes: None`.

## Risks

- Token lengths are byte counts, so cursor position resets and `bump_bytes` must stay UTF-8 boundary safe.
- The lexer intentionally does not emit diagnostics; changing error encoding can break parser diagnostics.
- Raw string and guarded-string scanning have subtle delimiter and suffix rules, including not consuming extra trailing `#`.
- Frontmatter recovery consumes large spans based on heuristic closing detection, so parser expectations must stay aligned.
- Unicode dependency version drift is compile-fatal by design.

## Test/Build Signals

`src/tests.rs` covers raw string validation, shebang stripping, smoke tokenization, comment styles, nested comments, literals, lifetimes, raw strings, suffixes, and frontmatter allowed/disallowed behavior. Build signals include `cargo test -p rustc_lexer` or bootstrap lexer tests, plus parser UI tests when token classification changes.
