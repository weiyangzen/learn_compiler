# Research: sources/rust/tests/ui/confuse-field-and-method/issue-2392.rs

## Purpose
This Rust UI test covers field-versus-method lookup diagnostics. It is a diagnostic regression fixture centered on `func`, `check_expression`, `main`, `run`, `FuncContainer`, `FuncContainerOuter` and expects diagnostics such as `no method named `closure` found`, `no method named `not_closure` found`, `no method named `boxed_closure` found`.

## Important APIs/Data Structures
- Functions and methods declared in the test: `func`, `check_expression`, `main`, `run`.
- Local types, traits, aliases, or unions: `FuncContainer`, `FuncContainerOuter`, `Obj`, `BoxedObj`, `Wrapper`.
- Constants and statics: No named items in this category.
- Macro definitions: No named items in this category.
- Impl blocks under test: `FuncContainerOuter`.

## Control Flow
The fixture compiles declarations specifically to trigger front-end diagnostics before any meaningful runtime execution occurs.

## Dependencies
- Direct imports or extern crates: No direct imports or extern crates.
- Path modules or module declarations: No explicit helper modules.
- Harness/compiler dependencies: Rust UI compiletest harness; expected diagnostic annotations in `//~` comments.

## Integration Points
This report belongs to the Rust `tests/ui` compiletest surface, so the file integrates through source annotations rather than a library API. Diagnostic matching integrates with `.stderr` baselines or inline `//~` annotations for `no method named `closure` found`, `no method named `not_closure` found`, `no method named `boxed_closure` found`, `no method named `f1` found`, `no method named `f2` found`, `no method named `f3` found`.

## Risks
diagnostic wording, spans, or error-code changes can require synchronized baseline updates.

## Test/Build Signals
Compiletest directives: none; the default UI compile mode applies. Expected errors: 6 unique diagnostic tokens, including `no method named `closure` found`, `no method named `not_closure` found`, `no method named `boxed_closure` found`, `no method named `f1` found`, `no method named `f2` found`, `no method named `f3` found`.
