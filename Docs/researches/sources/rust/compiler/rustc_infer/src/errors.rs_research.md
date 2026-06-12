# Research: sources/rust/compiler/rustc_infer/src/errors.rs

## Purpose

This file defines a diagnostic for an invalid opaque-type hidden-type relationship where an opaque type's hidden type is another opaque type from the same scope.

## Important APIs/Data Structures

The sole diagnostic struct is `OpaqueHiddenTypeDiag`. It derives `rustc_macros::Diagnostic` and carries three `Span` fields: the primary `span`, `opaque_type`, and `hidden_type`.

## Control Flow

There is no runtime control flow in this file. The derive macro and field attributes encode how rustc diagnostics render the error, labels, and notes when the struct is emitted.

## Dependencies

The file depends on `rustc_macros::Diagnostic` and `rustc_span::Span`.

## Integration Points

Opaque type inference and hidden-type registration code can construct and emit this diagnostic through the diagnostic context when it detects recursive same-scope opaque hidden types.

## Risks

Diagnostic text and span assignment need to remain accurate because they guide users toward moving one opaque type outside the defining scope. A wrong span can make the error difficult to act on.

## Test/Build Signals

Signals are successful diagnostic derive compilation and UI tests that exercise same-scope opaque hidden-type errors. No unit tests are local to this file.
