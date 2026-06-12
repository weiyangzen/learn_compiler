# Research: sources/rust/tests/ui/target-feature/abi-incompatible-target-feature-attribute.rs

## Purpose
This Rust UI fixture covers target_feature attribute, cfg, and target flag validation. It is a diagnostic test centered on `my_fun` and expects diagnostics such as `cannot be enabled with`.

## Important APIs/Data Structures
- Functions and methods declared in the test: `my_fun`.
- Local types, traits, aliases, or unions: No named items in this category.
- Constants and statics: No named items in this category.
- Macro definitions: No named items in this category.
- Attributes that shape the test surface: `target_feature`, `cfg_attr(x86, target_feature(enable = "soft-float"))`, `cfg_attr(riscv, target_feature(enable = "d"))`.
- Conditional compilation expressions: `x86, target_feature(enable = "soft-float")`, `riscv, target_feature(enable = "d")`.
- Target-feature APIs are exercised through `#[target_feature]`, `cfg(target_feature)`, target-specific feature gates, and rustc `-C target-feature` flags.

## Control Flow
The main path is compiler configuration: compiletest passes target flags or revisions, rustc validates feature availability and ABI compatibility, and only small item bodies are needed to attach attributes or force code generation.

## Dependencies
- Direct imports or extern crates: `minicore::*`, `minicore`.
- Path modules or module declarations: No explicit helper modules.
- Harness/compiler dependencies: Rust UI compiletest harness; compiletest directives; inline diagnostic expectations; nightly feature gates: no_core, riscv_target_feature, x87_target_feature; target specification tables, LLVM component availability, and rustc target option validation.

## Integration Points
The file integrates through the Rust `tests/ui` compiletest surface, with behavior encoded in source annotations, attributes, and small Rust declarations. Compiletest directives configure the mode and environment: `compile-flags: --crate-type=lib`, `revisions: x86 riscv`, `[x86] compile-flags: --target=x86_64-unknown-linux-gnu`, `[x86] needs-llvm-components: x86`, `[riscv] compile-flags: --target=riscv32e-unknown-none-elf`, `[riscv] needs-llvm-components: riscv`, `ignore-backends: gcc`, `add-minicore`, `ignore-tidy-linelength`. Revision-specific expectations are used for `x86`, `riscv`. Rustc invocation integration is visible through `compile-flags: --crate-type=lib`, `[x86] compile-flags: --target=x86_64-unknown-linux-gnu`, `[riscv] compile-flags: --target=riscv32e-unknown-none-elf`. Diagnostic matching integrates with inline `//~` annotations for `cannot be enabled with`. Target-specific revisions and `needs-llvm-components` annotations keep the test tied to supported backend feature tables.

## Risks
diagnostic wording, spans, applicability, or error-code changes can require synchronized expectation updates; compiletest directives are part of the behavior contract and can accidentally narrow or widen coverage; target tables, LLVM feature names, and ABI-compatibility rules are platform-sensitive.

## Test/Build Signals
Compiletest directives: `compile-flags: --crate-type=lib`, `revisions: x86 riscv`, `[x86] compile-flags: --target=x86_64-unknown-linux-gnu`, `[x86] needs-llvm-components: x86`, `[riscv] compile-flags: --target=riscv32e-unknown-none-elf`, `[riscv] needs-llvm-components: riscv`, `ignore-backends: gcc`, `add-minicore`, `ignore-tidy-linelength`. Feature gates: `no_core`, `riscv_target_feature`, `x87_target_feature`. Rustc/environment flags: `compile-flags: --crate-type=lib`, `[x86] compile-flags: --target=x86_64-unknown-linux-gnu`, `[riscv] compile-flags: --target=riscv32e-unknown-none-elf`. Expected errors: 1 unique diagnostic tokens, including `cannot be enabled with`.
