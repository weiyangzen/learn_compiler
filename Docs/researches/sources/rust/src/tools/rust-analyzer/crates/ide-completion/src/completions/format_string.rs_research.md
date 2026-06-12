# Research: sources/rust/src/tools/rust-analyzer/crates/ide-completion/src/completions/format_string.rs

## Purpose
This module completes identifiers inside Rust format string capture positions such as `format_args!("{foo}")`.

## Important APIs/data structures
- `format_string` is the entry point.
- `unescaped_brace` locates an active unescaped `{` before the cursor.
- Completion candidates include local bindings, constants, and statics.

## Control flow
The entry point first verifies that the expanded string is a format string. It computes the cursor's offset inside the original literal, checks whether the prefix ends after an unescaped opening brace not already followed by identifier text, and creates a replacement range from after `{` to the cursor. It then adds locals sorted by name and scope module definitions that are consts or statics.

## Dependencies
It depends on `ide_db::syntax_helpers::format_string::is_format_string`, HIR scope definitions, syntax string/token ranges, and completion item construction.

## Integration points
String literal completion calls this alongside env-var and ABI string completion. It relies on expanded-string classification while editing the original string range.

## Risks
Brace detection is string-prefix based and must correctly handle escaped braces. It only suggests locals, consts, and statics, not arbitrary expressions. Offset math uses original token ranges and can be sensitive to macro expansion mapping.

## Test/build signals
Inline tests cover wrapped format macros, no completion without braces, escaped braces, unescaped braces after escapes, local completions, const completions, and static completions.
