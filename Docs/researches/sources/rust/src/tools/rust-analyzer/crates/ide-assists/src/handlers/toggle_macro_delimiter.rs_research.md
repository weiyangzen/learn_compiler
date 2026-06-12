# Research: sources/rust/src/tools/rust-analyzer/crates/ide-assists/src/handlers/toggle_macro_delimiter.rs

## Purpose
This handler cycles macro call delimiters in the order parentheses to braces to brackets to parentheses. It also adjusts semicolons when converting between expression-like and item/statement macro delimiter forms.

## Important APIs/Data Structures
The entry point is `toggle_macro_delimiter(acc, ctx)`. Helpers include `is_macro_call`, `macro_semicolon`, and `needs_semicolon`. The implementation uses `ast::TokenTree`, delimiter tokens, `SyntaxEditor`, token helpers `previous_non_trivia_token` and `skip_trivia_token`, and a local `MacroDelims` enum.

## Control Flow
The assist finds a token tree at the cursor, checks that it belongs to a macro call, and requires the cursor to be on either delimiter token. It classifies the current delimiter from the left delimiter token. Parentheses are rewritten to braces and an existing semicolon is deleted. Brackets are rewritten to parentheses. Braces are rewritten to brackets; if the surrounding context needs a semicolon and one is not already present, a semicolon is inserted after the new right bracket.

## Dependencies
The handler depends on syntax token manipulation and macro-call shape detection. `needs_semicolon` inspects the macro call container to decide whether bracketed invocation needs statement punctuation in item lists, source files, associated item lists, extern item lists, macro item lists, or expression statements.

## Integration Points
The assist registers as `toggle_macro_delimiter` and uses the shared syntax editor. It applies both to normal parsed macro calls and to token trees preceded by `ident !`, which helps with some syntactic contexts.

## Risks
Delimiter classification is sensitive: the match is made on the left delimiter kind, and the enum includes right-delimiter variants even though those arms are effectively unreachable from that match. There is also a duplicated `T!['}']` pattern in the classification block, indicating a likely typo in dead code. Semicolon insertion/deletion is context-sensitive and has many edge cases around macro expressions versus macro items.

## Test/Build Signals
Tests cover parentheses, braces, brackets, indentation, unrelated parentheses, longer macros, nested macros, item/expression contexts, semicolon preservation and removal, and not-applicable non-macro token trees.
