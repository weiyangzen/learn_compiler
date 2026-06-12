# Research: sources/rust/tests/ui/target-feature/packedstack-combinations.rs

## Purpose
This Rust UI fixture covers target_feature attribute, cfg, and target flag validation. It is a UI compiletest test centered on `test` and primarily validates successful compilation, emitted artifacts, or runtime assertions.

## Important APIs/Data Structures
- Functions and methods declared in the test: `test`.
- Local types, traits, aliases, or unions: No named items in this category.
- Constants and statics: No named items in this category.
- Macro definitions: No named items in this category.
- Attributes that shape the test surface: `no_mangle`, `cfg_attr(backchain_attr,target_feature(enable = "backchain"))`.
- Conditional compilation expressions: `backchain_attr,target_feature(enable = "backchain")`.
- Target-feature APIs are exercised through `#[target_feature]`, `cfg(target_feature)`, target-specific feature gates, and rustc `-C target-feature` flags.

## Control Flow
The main path is compiler configuration: compiletest passes target flags or revisions, rustc validates feature availability and ABI compatibility, and only small item bodies are needed to attach attributes or force code generation.

## Dependencies
- Direct imports or extern crates: `minicore::*`, `minicore`.
- Path modules or module declarations: No explicit helper modules.
- Harness/compiler dependencies: Rust UI compiletest harness; compiletest directives; nightly feature gates: s390x_target_feature, no_core, lang_items; target specification tables, LLVM component availability, and rustc target option validation.

## Integration Points
The file integrates through the Rust `tests/ui` compiletest surface, with behavior encoded in source annotations, attributes, and small Rust declarations. Compiletest directives configure the mode and environment: `add-minicore`, `revisions: wrong_arch only_packedstack backchain_attr backchain_cli with_softfloat`, `compile-flags: -Zpacked-stack --crate-type=rlib`, `ignore-backends: gcc`, `[wrong_arch] compile-flags: --target=x86_64-unknown-linux-gnu`, `[wrong_arch] should-fail`, `[wrong_arch] needs-llvm-components: x86`, `[only_packedstack] compile-flags: --target=s390x-unknown-linux-gnu`, `[only_packedstack] build-pass`, `[only_packedstack] needs-llvm-components: systemz`, `[backchain_attr] compile-flags: --target=s390x-unknown-linux-gnu`, `[backchain_attr] build-fail`, plus 8 more. Revision-specific expectations are used for `wrong_arch`, `only_packedstack`, `backchain_attr`, `backchain_cli`, `with_softfloat`. Rustc invocation integration is visible through `compile-flags: -Zpacked-stack --crate-type=rlib`, `[wrong_arch] compile-flags: --target=x86_64-unknown-linux-gnu`, `[only_packedstack] compile-flags: --target=s390x-unknown-linux-gnu`, `[backchain_attr] compile-flags: --target=s390x-unknown-linux-gnu`, `[backchain_cli] compile-flags: -Ctarget-feature=+backchain --target=s390x-unknown-linux-gnu`, `[with_softfloat] compile-flags: -Ctarget-feature=+backchain`, `[with_softfloat] compile-flags: --target=s390x-unknown-none-softfloat`. Target-specific revisions and `needs-llvm-components` annotations keep the test tied to supported backend feature tables.

## Risks
compiletest directives are part of the behavior contract and can accidentally narrow or widen coverage; target tables, LLVM feature names, and ABI-compatibility rules are platform-sensitive.

## Test/Build Signals
Compiletest directives: `add-minicore`, `revisions: wrong_arch only_packedstack backchain_attr backchain_cli with_softfloat`, `compile-flags: -Zpacked-stack --crate-type=rlib`, `ignore-backends: gcc`, `[wrong_arch] compile-flags: --target=x86_64-unknown-linux-gnu`, `[wrong_arch] should-fail`, `[wrong_arch] needs-llvm-components: x86`, `[only_packedstack] compile-flags: --target=s390x-unknown-linux-gnu`, `[only_packedstack] build-pass`, `[only_packedstack] needs-llvm-components: systemz`, `[backchain_attr] compile-flags: --target=s390x-unknown-linux-gnu`, `[backchain_attr] build-fail`, `[backchain_attr] needs-llvm-components: systemz`, `[backchain_cli] compile-flags: -Ctarget-feature=+backchain --target=s390x-unknown-linux-gnu`, plus 6 more. Feature gates: `s390x_target_feature`, `no_core`, `lang_items`. Rustc/environment flags: `compile-flags: -Zpacked-stack --crate-type=rlib`, `[wrong_arch] compile-flags: --target=x86_64-unknown-linux-gnu`, `[only_packedstack] compile-flags: --target=s390x-unknown-linux-gnu`, `[backchain_attr] compile-flags: --target=s390x-unknown-linux-gnu`, `[backchain_cli] compile-flags: -Ctarget-feature=+backchain --target=s390x-unknown-linux-gnu`, `[with_softfloat] compile-flags: -Ctarget-feature=+backchain`, `[with_softfloat] compile-flags: --target=s390x-unknown-none-softfloat`. Build signal: the test is expected to pass compiler checking/building without diagnostics.
