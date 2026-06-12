# Research: sources/rust/compiler/rustc_error_messages/src/lib.rs

## Purpose

`lib.rs` defines core diagnostic message and argument types, span-label containers, Fluent integration, and locale-aware list formatting for rustc diagnostics.

## Important APIs/Data Structures

Important exports include `FluentType`, `FluentArgs`, `FluentError`, `FluentValue`, `LanguageIdentifier`, `langid`, `DiagArgFromDisplay`, `register_functions`, `DiagMessage`, `SpanLabel`, `MultiSpan`, `DiagArgName`, `DiagArgValue`, `DiagArgMap`, and `IntoDiagArg`. `MultiSpan` stores primary spans and labeled spans. `DiagArgValue` stores strings, small numbers, and string lists joined by "and".

## Control Flow

`register_functions` adds the custom `STREQ` Fluent function. `MultiSpan` constructors and mutators collect primary spans and labels, while `span_labels` ensures every primary span appears in rendered labels. `fluent_value_from_str_list_sep_by_and` wraps a vector of strings in a custom `FluentType` that memoizes an ICU list formatter for the target locale. `From<DiagArgValue> for FluentValue` converts diagnostic arguments at emission time.

## Dependencies

The module depends on Fluent, ICU list/locale, `intl_memoizer`, baked ICU data, rustc serialization and stable hash derives, `rustc_span::Span`, and `FxIndexMap`.

## Integration Points

`rustc_errors` consumes these types for diagnostic construction and rendering. Diagnostic derive macros target `DiagMessage`, `MultiSpan`, `DiagArgMap`, and `IntoDiagArg` to assemble translated or non-translated diagnostics.

## Risks

`DiagMessage::Inline` is not directly string-accessible, so code must avoid assuming all messages are eager strings. `MultiSpan::clone_ignoring_labels` exists because translated labels can lose required args if reused. Locale fallback and ICU formatter construction must remain robust for unsupported language identifiers.

## Test/Build Signals

Signals include diagnostic UI tests, serialization/stable-hash build checks, Fluent function tests, `MultiSpan` label rendering tests, and locale-aware list formatting tests with fallback to baked English locale.
