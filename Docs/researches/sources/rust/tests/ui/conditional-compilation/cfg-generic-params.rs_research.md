# Research: sources/rust/tests/ui/conditional-compilation/cfg-generic-params.rs

## Purpose
This Rust UI test covers conditional compilation parsing, validation, and name resolution. It is a diagnostic regression fixture centered on `f_lt`, `f_ty`, `f_lt_no`, `f_lt_yes`, `WhereGood`, `WhereBad` and expects diagnostics such as `only lifetime parameters can be used in this context`, `cannot find attribute `unknown` in this scope`.

## Important APIs/Data Structures
- Functions and methods declared in the test: `f_lt`, `f_ty`, `f_lt_no`, `f_lt_yes`, `f_ty_no`, `f_ty_yes`, `main`.
- Local types, traits, aliases, or unions: `WhereGood`, `WhereBad`, `WhereNo`, `WhereYes`, `FnGood`, `FnBad`, `PolyGood`, `PolyBad`, `FnNo`, `FnYes`, `PolyNo`, `PolyYes`.
- Constants and statics: No named items in this category.
- Macro definitions: No named items in this category.
- Conditional-compilation expressions and attributes: `yes`, `false`, `FALSE, unknown`, `yes, unknown`.

## Control Flow
The compiler evaluates `cfg` and `cfg_attr` predicates before or during parsing/name resolution, so the interesting paths are item inclusion, attribute expansion, and validation of malformed predicates rather than ordinary runtime execution.

## Dependencies
- Direct imports or extern crates: No direct imports or extern crates.
- Path modules or module declarations: No explicit helper modules.
- Harness/compiler dependencies: Rust UI compiletest harness; compiletest `//@` directives; expected diagnostic annotations in `//~` comments; rustc cfg/cfg_attr parser, evaluator, and name resolver.

## Integration Points
This report belongs to the Rust `tests/ui` compiletest surface, so the file integrates through source annotations rather than a library API. Compiletest directives configure the mode and environment: `compile-flags:--cfg yes --check-cfg=cfg(yes,no)`. Rustc invocation integration is visible through `compile-flags:--cfg yes --check-cfg=cfg(yes,no)`. Diagnostic matching integrates with `.stderr` baselines or inline `//~` annotations for `only lifetime parameters can be used in this context`, `cannot find attribute `unknown` in this scope`.

## Risks
diagnostic wording, spans, or error-code changes can require synchronized baseline updates; compiletest directives are part of the behavior contract and can accidentally narrow or widen coverage; cfg parser recovery and early attribute expansion are span-sensitive.

## Test/Build Signals
Compiletest directives: `compile-flags:--cfg yes --check-cfg=cfg(yes,no)`. Rustc/environment flags: `compile-flags:--cfg yes --check-cfg=cfg(yes,no)`. Expected errors: 2 unique diagnostic tokens, including `only lifetime parameters can be used in this context`, `cannot find attribute `unknown` in this scope`.
