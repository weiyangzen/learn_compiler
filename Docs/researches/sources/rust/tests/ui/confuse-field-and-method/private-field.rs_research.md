# Research: sources/rust/tests/ui/confuse-field-and-method/private-field.rs

## Purpose
This Rust UI test covers field-versus-method lookup diagnostics. It is a diagnostic regression fixture centered on `new`, `main`, `Dog` and expects diagnostics such as `no method`.

## Important APIs/Data Structures
- Functions and methods declared in the test: `new`, `main`.
- Local types, traits, aliases, or unions: `Dog`.
- Constants and statics: No named items in this category.
- Macro definitions: No named items in this category.
- Impl blocks under test: `Dog`.

## Control Flow
The fixture compiles declarations specifically to trigger front-end diagnostics before any meaningful runtime execution occurs.

## Dependencies
- Direct imports or extern crates: No direct imports or extern crates.
- Path modules or module declarations: No explicit helper modules.
- Harness/compiler dependencies: Rust UI compiletest harness; expected diagnostic annotations in `//~` comments.

## Integration Points
This report belongs to the Rust `tests/ui` compiletest surface, so the file integrates through source annotations rather than a library API. Diagnostic matching integrates with `.stderr` baselines or inline `//~` annotations for `no method`.

## Risks
diagnostic wording, spans, or error-code changes can require synchronized baseline updates.

## Test/Build Signals
Compiletest directives: none; the default UI compile mode applies. Expected errors: 1 unique diagnostic tokens, including `no method`.
