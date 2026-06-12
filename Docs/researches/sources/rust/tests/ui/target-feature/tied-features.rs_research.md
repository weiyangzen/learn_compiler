# Research: sources/rust/tests/ui/target-feature/tied-features.rs

## Purpose
This Rust UI fixture covers target_feature attribute, cfg, and target flag validation. It is a diagnostic test centered on `main`, `inner`, `foo`, `bar` and expects diagnostics such as `must all be either enabled or disabled together`.

## Important APIs/Data Structures
- Functions and methods declared in the test: `main`, `inner`, `foo`, `bar`, `baz`, `unused`.
- Local types, traits, aliases, or unions: No named items in this category.
- Constants and statics: No named items in this category.
- Macro definitions: No named items in this category.
- Attributes that shape the test surface: `target_feature(enable = "pacg")`, `target_feature(enable = "paca")`, `target_feature(enable = "paca,pacg")`.
- Target-feature APIs are exercised through `#[target_feature]`, `cfg(target_feature)`, target-specific feature gates, and rustc `-C target-feature` flags.

## Control Flow
The main path is compiler configuration: compiletest passes target flags or revisions, rustc validates feature availability and ABI compatibility, and only small item bodies are needed to attach attributes or force code generation.

## Dependencies
- Direct imports or extern crates: `minicore::*`, `minicore`.
- Path modules or module declarations: No explicit helper modules.
- Harness/compiler dependencies: Rust UI compiletest harness; compiletest directives; inline diagnostic expectations; nightly feature gates: no_core; target specification tables, LLVM component availability, and rustc target option validation.

## Integration Points
The file integrates through the Rust `tests/ui` compiletest surface, with behavior encoded in source annotations, attributes, and small Rust declarations. Compiletest directives configure the mode and environment: `add-minicore`, `compile-flags: --crate-type=rlib --target=aarch64-unknown-linux-gnu`, `needs-llvm-components: aarch64`, `ignore-backends: gcc`. Rustc invocation integration is visible through `compile-flags: --crate-type=rlib --target=aarch64-unknown-linux-gnu`. Diagnostic matching integrates with inline `//~` annotations for `must all be either enabled or disabled together`. Target-specific revisions and `needs-llvm-components` annotations keep the test tied to supported backend feature tables.

## Risks
diagnostic wording, spans, applicability, or error-code changes can require synchronized expectation updates; compiletest directives are part of the behavior contract and can accidentally narrow or widen coverage; target tables, LLVM feature names, and ABI-compatibility rules are platform-sensitive.

## Test/Build Signals
Compiletest directives: `add-minicore`, `compile-flags: --crate-type=rlib --target=aarch64-unknown-linux-gnu`, `needs-llvm-components: aarch64`, `ignore-backends: gcc`. Feature gates: `no_core`. Rustc/environment flags: `compile-flags: --crate-type=rlib --target=aarch64-unknown-linux-gnu`. Expected errors: 1 unique diagnostic tokens, including `must all be either enabled or disabled together`.
