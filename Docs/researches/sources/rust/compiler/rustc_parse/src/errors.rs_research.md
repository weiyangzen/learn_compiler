# Research: sources/rust/compiler/rustc_parse/src/errors.rs

## Purpose
This file centralizes structured parser and lexer diagnostics for `rustc_parse`. It defines diagnostic structs, enums, suggestions, labels, notes, and a few custom `Subdiagnostic` implementations used when parsing Rust syntax and recovering from common mistakes.

## Important APIs/Data Structures
- Most entries derive `Diagnostic` or `Subdiagnostic` from `rustc_macros`, using attributes such as `#[diag]`, `#[primary_span]`, `#[label]`, `#[note]`, `#[help]`, `#[suggestion]`, and `#[multipart_suggestion]`.
- Common fields are `Span`, `Vec<Span>`, `Symbol`, `Ident`, `String`, `Cow<'static, str>`, `Applicability`, and parser-specific metadata.
- Reusable suggestion structs include `AddParen`, `WrapType`, `WrapInExplicitBlock`, `TernaryOperatorSuggestion`, `MaybeMissingLet`, `MaybeComparison`, `ParenRangeSuggestion`, and others.
- Parser diagnostic enums encode variant-specific recovery advice, for example `BadTypePlusSub`, `InvalidVariableDeclarationSub`, `InvalidComparisonOperatorSub`, `MissingInInForLoopSub`, `StructLiteralNotAllowedHereSugg`, `InvalidMutInPattern`, `UnexpectedExpressionInPatternSugg`, and `ForbiddenLetReason`.
- `MismatchedClosingDelimiter` is the typed diagnostic consumed by lexer delimiter diagnostics.
- `HiddenUnicodeCodepointsDiag`, `HiddenUnicodeCodepointsDiagLabels`, `HiddenUnicodeCodepointsDiagSub`, `UnicodeTextFlow`, `UnicodeCharNoteSub`, and `UnicodeTextFlowSuggestion` support text-direction-codepoint lint diagnostics from the lexer.
- `TokenDescription` maps special tokens, keywords, doc comments, and invisible metavariable delimiters into user-facing descriptions.
- `Case` implements `IntoDiagArg` for keyword case diagnostics.

## Control Flow
There is little direct runtime control flow; the file is primarily declarative. Parser and lexer code instantiate these types and pass them to `DiagCtxtHandle::emit_err`, `create_err`, `buffer_lint`, `dyn_buffer_lint`, or fatal diagnostic builders.

Derived diagnostics expand into formatting and emission logic based on the annotated fields. Custom `Subdiagnostic` implementations add more dynamic behavior where derive attributes are not expressive enough, such as iterating over Unicode codepoint spans and adding multiple labels or multipart suggestions.

Diagnostics are grouped by syntax domain. Early definitions cover type and expression recovery such as ambiguous `+`, `await`, invalid variable declarations, logical/comparison operators, labels, ternary syntax, `if`/`let` chain problems, struct fields, loops, match arms, and frontmatter. Later sections cover attributes, macro syntax, paths, generics, patterns, type syntax, edition help, inline assembly operands, Unicode text flow, reserved prefixes, and guarded-string migration lints.

## Dependencies
- Depends on `rustc_errors` for diagnostic traits, emission guarantees, diagnostic levels, applicability, suggestion style, message construction, and error codes.
- Depends on `rustc_macros` for deriving diagnostic implementations.
- Depends on `rustc_span` for spans, identifiers, symbols, editions, and latest stable edition data.
- Depends on `rustc_ast::token` for token classification, invisible delimiter origins, metavariable kinds, and parser token descriptions.
- Depends on `rustc_ast_pretty::pprust` for pretty-printing support in diagnostics that need user-facing token or AST text.
- Depends on `rustc_session::errors::ExprParenthesesNeeded` for shared expression-parentheses suggestions.

## Integration Points
- Parser modules import these types to emit recoverable syntax diagnostics and machine-applicable fixes.
- Lexer modules use diagnostics here for unknown tokens, raw identifiers/lifetimes, frontmatter, Unicode text-flow lints, raw string/literal errors, reserved prefixes, guarded strings, and mismatched delimiters.
- Fluent diagnostic keys and diagnostic derive metadata must match message catalog expectations used by `rustc_errors`.
- Error code constants from `rustc_errors::codes::*` attach stable compiler error codes to selected diagnostics.
- `TokenDescription::from_token` integrates parser token expectation messages with `rustc_ast::token::Token`.

## Risks
- Incorrect `Applicability::MachineApplicable` can produce unsafe or wrong rustfix edits.
- Span selection is central to diagnostic quality. Bad spans can hide the relevant code, overlap awkwardly, or make multipart suggestions invalid.
- This file is shared across parser and lexer domains; renaming a diagnostic type or field requires updating all constructors.
- Custom Unicode subdiagnostics build suggestions manually. Changes must preserve escaping/removal behavior for literals, comments, and doc comments.
- Edition-sensitive diagnostics need to stay consistent with lexer/parser edition gates for Rust 2021 and Rust 2024 syntax migrations.
- Large diagnostic files are prone to duplicate messages and inconsistent style if new diagnostics do not reuse existing helper structs.

## Test/Build Signals
- Compile signal comes from diagnostic derives successfully expanding and all constructors matching field names/types.
- UI tests should validate emitted messages, labels, notes, error codes, and suggestions for parser and lexer recovery cases.
- Rustfix tests are important for machine-applicable suggestions and multipart edits.
- Tidy/diagnostic tooling may validate diagnostic keys, style, and error-code usage.
