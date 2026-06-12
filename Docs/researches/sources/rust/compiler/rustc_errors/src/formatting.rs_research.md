# Research: sources/rust/compiler/rustc_errors/src/formatting.rs

## Purpose
This file formats `DiagMessage` values into concrete strings, including inline Fluent messages with diagnostic arguments. It is the bridge between rustc's structured diagnostic messages and text consumed by emitters.

## Important APIs and data structures
`format_diag_message` formats a single `DiagMessage`, returning borrowed text for already formatted strings and owned text for Fluent inline messages. `format_diag_messages` concatenates multiple styled message parts after formatting. `DiagMessageAddArg` and `EagerDiagMessageBuilder` support eager formatting of an inline Fluent message by collecting arguments and producing a `DiagMessage::Str`.

## Control flow
`format_fluent_str` wraps an inline message as a temporary Fluent resource under a generated ID, creates an English bundle, disables isolating, registers compiler Fluent functions, converts the `DiagArgMap` to `FluentArgs`, formats the pattern, and panics if Fluent reports errors. Eager formatting starts from an inline `DiagMessage`, accumulates args with duplicate-value debug assertions, then calls the same formatter.

## Dependencies
The file depends on `rustc_error_messages` for `DiagMessage`, diagnostic argument types, `FluentArgs`, language IDs, and registered Fluent functions. It uses this crate's re-exported `fluent_bundle::FluentResource` and `Style`.

## Integration points
All emitters call these functions when rendering titles, labels, child messages, and suggestions. `Diag::arg` populates the argument map consumed here. Derived diagnostics from `rustc_macros` commonly produce inline Fluent messages and arguments that eventually pass through this file.

## Risks
Invalid Fluent syntax or missing arguments panic during formatting. Eager formatting rejects already formatted messages, so callers must know whether their message is inline. `format_diag_messages` concatenates message parts without separators, relying on callers to supply spacing or styled fragments correctly.

## Test/build signals
There are no local unit tests. Diagnostic UI tests and macro-generated diagnostics are the main behavioral signal. Build signal catches changes to Fluent APIs and registered function signatures.
