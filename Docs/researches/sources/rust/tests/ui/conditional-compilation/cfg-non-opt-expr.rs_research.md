# Research: sources/rust/tests/ui/conditional-compilation/cfg-non-opt-expr.rs

## Purpose
This Rust UI test covers conditional compilation parsing, validation, and name resolution. It is a diagnostic regression fixture centered on `main` and expects diagnostics such as `removing an expression is not supported in this position`.

## Important APIs/Data Structures
- Functions and methods declared in the test: `main`.
- Local types, traits, aliases, or unions: No named items in this category.
- Constants and statics: No named items in this category.
- Macro definitions: No named items in this category.
- Conditional-compilation expressions and attributes: `false`.

## Control Flow
The compiler evaluates `cfg` and `cfg_attr` predicates before or during parsing/name resolution, so the interesting paths are item inclusion, attribute expansion, and validation of malformed predicates rather than ordinary runtime execution.

## Dependencies
- Direct imports or extern crates: No direct imports or extern crates.
- Path modules or module declarations: No explicit helper modules.
- Harness/compiler dependencies: Rust UI compiletest harness; expected diagnostic annotations in `//~` comments; nightly feature gates: stmt_expr_attributes, custom_test_frameworks; rustc cfg/cfg_attr parser, evaluator, and name resolver.

## Integration Points
This report belongs to the Rust `tests/ui` compiletest surface, so the file integrates through source annotations rather than a library API. Diagnostic matching integrates with `.stderr` baselines or inline `//~` annotations for `removing an expression is not supported in this position`.

## Risks
diagnostic wording, spans, or error-code changes can require synchronized baseline updates; cfg parser recovery and early attribute expansion are span-sensitive.

## Test/Build Signals
Compiletest directives: none; the default UI compile mode applies. Feature gates: `stmt_expr_attributes`, `custom_test_frameworks`. Expected errors: 1 unique diagnostic tokens, including `removing an expression is not supported in this position`.
