# Research: sources/rust/tests/ui/conditional-compilation/cfg-attr-cfg-2.rs

## Purpose
This Rust UI test covers conditional compilation parsing, validation, and name resolution. It is a diagnostic regression fixture centered on `main` and expects diagnostics such as ``main` function not found in crate `cfg_attr_cfg_2``.

## Important APIs/Data Structures
- Functions and methods declared in the test: `main`.
- Local types, traits, aliases, or unions: No named items in this category.
- Constants and statics: No named items in this category.
- Macro definitions: No named items in this category.
- Conditional-compilation expressions and attributes: `foo, cfg(bar)`.

## Control Flow
The compiler evaluates `cfg` and `cfg_attr` predicates before or during parsing/name resolution, so the interesting paths are item inclusion, attribute expansion, and validation of malformed predicates rather than ordinary runtime execution.

## Dependencies
- Direct imports or extern crates: No direct imports or extern crates.
- Path modules or module declarations: No explicit helper modules.
- Harness/compiler dependencies: Rust UI compiletest harness; compiletest `//@` directives; expected diagnostic annotations in `//~` comments; rustc cfg/cfg_attr parser, evaluator, and name resolver.

## Integration Points
This report belongs to the Rust `tests/ui` compiletest surface, so the file integrates through source annotations rather than a library API. Compiletest directives configure the mode and environment: `compile-flags: --cfg foo --check-cfg=cfg(foo,bar)`. Rustc invocation integration is visible through `compile-flags: --cfg foo --check-cfg=cfg(foo,bar)`. Diagnostic matching integrates with `.stderr` baselines or inline `//~` annotations for ``main` function not found in crate `cfg_attr_cfg_2``.

## Risks
diagnostic wording, spans, or error-code changes can require synchronized baseline updates; compiletest directives are part of the behavior contract and can accidentally narrow or widen coverage; cfg parser recovery and early attribute expansion are span-sensitive.

## Test/Build Signals
Compiletest directives: `compile-flags: --cfg foo --check-cfg=cfg(foo,bar)`. Rustc/environment flags: `compile-flags: --cfg foo --check-cfg=cfg(foo,bar)`. Expected errors: 1 unique diagnostic tokens, including ``main` function not found in crate `cfg_attr_cfg_2``.
