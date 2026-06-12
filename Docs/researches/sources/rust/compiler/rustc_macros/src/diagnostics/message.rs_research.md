# Research: sources/rust/compiler/rustc_macros/src/diagnostics/message.rs

## Purpose

`message.rs` validates inline Fluent-style diagnostic messages and turns them into `rustc_errors::DiagMessage` token streams for the diagnostics macros.

## Important APIs and Data Structures

- `Message { attr_span, message_span, value }` stores a diagnostic message and the spans needed for validation.
- `Message::diag_message` verifies the message and emits `DiagMessage::Inline(Cow::Borrowed(...))`.
- `verify_variables_used` parses Fluent syntax and checks referenced variables against derive fields when a variant is available.
- `variable_references` walks Fluent AST patterns, select expressions, and inline expressions.
- `verify_message_style` enforces rustc style rules for lowercase starts and no trailing period.
- `verify_message_formatting` checks multiline indentation.
- `ALLOWED_CAPITALIZED_WORDS` lists accepted uppercase first words.

## Control Flow

Every message is parsed as a generated Fluent resource entry. If a derive variant is provided, the code collects its field identifiers and emits errors for variable references that do not correspond to fields. It then applies style and indentation validation before returning inline diagnostic-message tokens.

## Dependencies

The module depends on `fluent-bundle`, `fluent-syntax`, `proc_macro2`, `quote`, `syn` raw-ident handling, `synstructure::VariantInfo`, and `span_err`.

## Integration Points

`diagnostic_builder`, `subdiagnostic`, and `msg_macro` use `Message` to validate messages before generating rustc error calls. The generated `DiagMessage` type belongs to `rustc_errors`.

## Risks

Validation assumes the Fluent resource parses successfully; malformed message strings can panic if `try_new(...).unwrap()` fails. Variable checking is skipped for standalone `msg!` and some subdiagnostic contexts. The style allowlist must be maintained as rustc diagnostic wording evolves.

## Test and Build Signals

Signals include UI tests for unknown variables, uppercase starts, trailing periods, bad multiline indentation, raw identifier field references, Fluent select-variable traversal, and successful generation of inline `DiagMessage` values.
