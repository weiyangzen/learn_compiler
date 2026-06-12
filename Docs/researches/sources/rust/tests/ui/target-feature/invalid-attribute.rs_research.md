# Research: sources/rust/tests/ui/target-feature/invalid-attribute.rs

## Purpose
This Rust UI fixture covers target_feature attribute, cfg, and target flag validation. It is a diagnostic test centered on `foo`, `test`, `main`, `hey`, `Foo`, `Bar` and expects diagnostics such as `attribute cannot be used on`, `malformed `target_feature` attribute`, `not valid for this target`.

## Important APIs/Data Structures
- Functions and methods declared in the test: `foo`, `test`, `main`, `hey`, `typo_sse`, `typo_avx512`.
- Local types, traits, aliases, or unions: `Foo`, `Bar`, `Qux`, `Baz`, `Quux`, `Uwu`.
- Constants and statics: `FOO`, `A`.
- Macro definitions: No named items in this category.
- Impl blocks under test: `Quux for u8`, `Foo`, `Quux for Foo`.
- Attributes that shape the test surface: `target_feature(enable = "sse2")`, `target_feature(enable = "foo")`, `target_feature(bar)`, `target_feature(disable = "baz")`, `inline(always)`, `target_feature(..)`, `target_feature(enable = "+sse2")`, `target_feature(enable = "sse5")`, `target_feature(enable = "avx512")`.
- Target-feature APIs are exercised through `#[target_feature]`, `cfg(target_feature)`, target-specific feature gates, and rustc `-C target-feature` flags.

## Control Flow
The main path is compiler configuration: compiletest passes target flags or revisions, rustc validates feature availability and ABI compatibility, and only small item bodies are needed to attach attributes or force code generation.

## Dependencies
- Direct imports or extern crates: `minicore::*`, `minicore::mem::transmute`, `minicore`.
- Path modules or module declarations: No explicit helper modules.
- Harness/compiler dependencies: Rust UI compiletest harness; compiletest directives; inline diagnostic expectations; nightly feature gates: no_core; target specification tables, LLVM component availability, and rustc target option validation.

## Integration Points
The file integrates through the Rust `tests/ui` compiletest surface, with behavior encoded in source annotations, attributes, and small Rust declarations. Compiletest directives configure the mode and environment: `add-minicore`, `compile-flags: --target=x86_64-unknown-linux-gnu`, `needs-llvm-components: x86`. Rustc invocation integration is visible through `compile-flags: --target=x86_64-unknown-linux-gnu`. Diagnostic matching integrates with inline `//~` annotations for `attribute cannot be used on`, `malformed `target_feature` attribute`, `not valid for this target`, `cannot use `#[inline(always)]``, `missing: `foo``, ``#[target_feature(..)]` cannot be applied to safe trait method`, plus 4 more. Target-specific revisions and `needs-llvm-components` annotations keep the test tied to supported backend feature tables.

## Risks
diagnostic wording, spans, applicability, or error-code changes can require synchronized expectation updates; compiletest directives are part of the behavior contract and can accidentally narrow or widen coverage; target tables, LLVM feature names, and ABI-compatibility rules are platform-sensitive.

## Test/Build Signals
Compiletest directives: `add-minicore`, `compile-flags: --target=x86_64-unknown-linux-gnu`, `needs-llvm-components: x86`. Feature gates: `no_core`. Rustc/environment flags: `compile-flags: --target=x86_64-unknown-linux-gnu`. Expected errors: 10 unique diagnostic tokens, including `attribute cannot be used on`, `malformed `target_feature` attribute`, `not valid for this target`, `cannot use `#[inline(always)]``, `missing: `foo``, ``#[target_feature(..)]` cannot be applied to safe trait method`, plus 4 more.
