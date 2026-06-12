# Research: sources/rust/tests/ui/parser/utf16-le-without-bom.rs

## Purpose
This UI parser test targets the syntax scenario named `utf16-le-without-bom.rs` and keeps rustc parse or recovery behavior stable. In the broader `parser` UI-test area, it exercises parser and lexer behavior for deliberately narrow syntax cases.

## Important APIs/Data Structures
- The source is primarily syntax-level test data; its important structures are the Rust tokens, attributes, and patterns embedded in item or statement positions.
- Important tested constructs: Unicode or encoding handling.

## Control Flow
- rustc parses the crate, applies UI-test directives, and either reaches later compiler phases or emits annotated parse/lex diagnostics.
- Focused constructs in the file include Unicode or encoding handling.

## Dependencies
- Rust compiler UI-test harness directives (`//@ ...`) drive compilation mode, revisions, editions, flags, and auxiliary crates.

## Integration Points
- Integrates with rustc lexer/parser recovery, AST lowering entry points for item/type/pattern/expression grammar, and UI stderr normalization.

## Risks
- Parser recovery, token splitting, delimiter matching, and diagnostic span changes can alter the expected UI output.
- Unicode and encoding cases are sensitive to byte offsets, normalization, lexer classification, and diagnostic rendering.

## Test/Build Signals
- Visible UI directives: //@ reference: input.encoding.utf8; //@ dont-require-annotations: ERROR.
- No inline `//~` diagnostics are visible; pass/fail intent comes from directives or compile outcome.
- The expected signal is determined by the UI harness defaults and any generated stderr snapshot for this source.
