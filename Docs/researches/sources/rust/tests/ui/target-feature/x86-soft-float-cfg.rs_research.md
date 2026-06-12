# Research: sources/rust/tests/ui/target-feature/x86-soft-float-cfg.rs

## Purpose
This Rust UI fixture covers target_feature attribute, cfg, and target flag validation. It is a check-pass test and primarily validates successful compilation, emitted artifacts, or runtime assertions.

## Important APIs/Data Structures
- Functions and methods declared in the test: No named items in this category.
- Local types, traits, aliases, or unions: No named items in this category.
- Constants and statics: No named items in this category.
- Macro definitions: No named items in this category.
- Attributes that shape the test surface: `cfg(target_feature = "soft-float")`.
- Conditional compilation expressions: `target_feature = "soft-float"`.
- Target-feature APIs are exercised through `#[target_feature]`, `cfg(target_feature)`, target-specific feature gates, and rustc `-C target-feature` flags.

## Control Flow
The main path is compiler configuration: compiletest passes target flags or revisions, rustc validates feature availability and ABI compatibility, and only small item bodies are needed to attach attributes or force code generation.

## Dependencies
- Direct imports or extern crates: No direct imports or extern crates.
- Path modules or module declarations: No explicit helper modules.
- Harness/compiler dependencies: Rust UI compiletest harness; compiletest directives; nightly feature gates: no_core; target specification tables, LLVM component availability, and rustc target option validation.

## Integration Points
The file integrates through the Rust `tests/ui` compiletest surface, with behavior encoded in source annotations, attributes, and small Rust declarations. Compiletest directives configure the mode and environment: `revisions: soft hard`, `[hard] compile-flags: --target=x86_64-unknown-linux-gnu --crate-type=lib`, `[hard] needs-llvm-components: x86`, `[soft] compile-flags: --target=x86_64-unknown-none --crate-type=lib`, `[soft] needs-llvm-components: x86`, `check-pass`, `ignore-backends: gcc`, `add-minicore`. Revision-specific expectations are used for `soft`, `hard`. Rustc invocation integration is visible through `[hard] compile-flags: --target=x86_64-unknown-linux-gnu --crate-type=lib`, `[soft] compile-flags: --target=x86_64-unknown-none --crate-type=lib`. Target-specific revisions and `needs-llvm-components` annotations keep the test tied to supported backend feature tables.

## Risks
compiletest directives are part of the behavior contract and can accidentally narrow or widen coverage; target tables, LLVM feature names, and ABI-compatibility rules are platform-sensitive.

## Test/Build Signals
Compiletest directives: `revisions: soft hard`, `[hard] compile-flags: --target=x86_64-unknown-linux-gnu --crate-type=lib`, `[hard] needs-llvm-components: x86`, `[soft] compile-flags: --target=x86_64-unknown-none --crate-type=lib`, `[soft] needs-llvm-components: x86`, `check-pass`, `ignore-backends: gcc`, `add-minicore`. Feature gates: `no_core`. Rustc/environment flags: `[hard] compile-flags: --target=x86_64-unknown-linux-gnu --crate-type=lib`, `[soft] compile-flags: --target=x86_64-unknown-none --crate-type=lib`. Build signal: the test is expected to pass compiler checking/building without diagnostics.
