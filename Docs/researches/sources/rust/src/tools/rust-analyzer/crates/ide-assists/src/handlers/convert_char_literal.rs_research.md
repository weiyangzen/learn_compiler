# Research: sources/rust/src/tools/rust-analyzer/crates/ide-assists/src/handlers/convert_char_literal.rs

## Purpose
This handler offers conversions from a character literal to escape representations, currently ASCII hex escapes for ASCII characters and Unicode escapes for all valid characters.

## Important APIs/Data Structures
- `convert_char_literal(acc, ctx)` is the only handler.
- It uses `ast::LiteralKind::Char`, token text, literal value decoding, and `GroupLabel("Convert char representation")`.
- Each candidate is registered as `refactor_rewrite("convert_char_literal")`.

## Control Flow
The assist requires an empty selection, finds a literal at the cursor, and exits unless it is a char literal whose value decodes successfully. It captures the original token text and range, then builds candidate replacement strings. ASCII characters get a `'\xNN'` candidate; every character gets a `'\u{...}'` candidate. No-op candidates matching the original text are skipped.

## Dependencies
The file depends only on syntax token/literal APIs and the local assist registry. It does not use semantic analysis.

## Integration Points
The assist appears as grouped refactor options at the literal range and edits only the current token text.

## Risks
The conversion uses decoded scalar value and normalizes escape spelling, so it intentionally loses the user's original escape style. ASCII escaping is only offered for ASCII values. The handler relies on `literal.value().ok()` and will not offer assists for malformed char literals.

## Test/Build Signals
Tests use label-based assist checks to verify ASCII and Unicode conversions and no-op skipping for literals already in a target representation.
