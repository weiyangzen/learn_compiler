# Research: sources/rust/compiler/rustc_macros/src/diagnostics/msg_macro.rs

## Purpose

`msg_macro.rs` implements the standalone `msg!` proc macro for constructing translatable inline `DiagMessage` values from string literals.

## Important APIs and Data Structures

- `msg_macro` is the macro entry point.
- It parses the input as a single `syn::LitStr`.
- It constructs `Message { attr_span, message_span, value }`.

## Control Flow

The macro parses its token input as a string literal. It uses the literal span for both attribute and message validation spans, calls `Message::diag_message(None)`, and returns the generated token stream. Passing `None` skips derive-field variable checking while retaining style and formatting validation.

## Dependencies

The file depends on `syn` parsing and the shared `Message` type.

## Integration Points

`diagnostics::mod` re-exports this function, and `rustc_macros::lib` exposes it as the `msg!` proc macro. Call sites use it where they want a `DiagMessage` without defining a full diagnostic struct.

## Risks

Only literal inputs are accepted. Since there is no derive variant, Fluent variable references cannot be checked against available diagnostic arguments here. Validation behavior otherwise follows `message.rs`, including possible formatting/style errors.

## Test and Build Signals

Signals include macro expansion for valid literals, compile errors for non-literal input, style validation failures, and successful use of the generated value in `rustc_errors` APIs.
