# Research: sources/rust/tests/ui/target-feature/retpoline-target-feature-flag.rs

## Purpose
This Rust UI fixture covers target_feature attribute, cfg, and target flag validation. It is a UI compiletest test and primarily validates successful compilation, emitted artifacts, or runtime assertions.

## Important APIs/Data Structures
- Functions and methods declared in the test: No named items in this category.
- Local types, traits, aliases, or unions: No named items in this category.
- Constants and statics: No named items in this category.
- Macro definitions: No named items in this category.
- Target-feature APIs are exercised through `#[target_feature]`, `cfg(target_feature)`, target-specific feature gates, and rustc `-C target-feature` flags.

## Control Flow
The main path is compiler configuration: compiletest passes target flags or revisions, rustc validates feature availability and ABI compatibility, and only small item bodies are needed to attach attributes or force code generation.

## Dependencies
- Direct imports or extern crates: `minicore`.
- Path modules or module declarations: No explicit helper modules.
- Harness/compiler dependencies: Rust UI compiletest harness; compiletest directives; nightly feature gates: no_core; target specification tables, LLVM component availability, and rustc target option validation.

## Integration Points
The file integrates through the Rust `tests/ui` compiletest surface, with behavior encoded in source annotations, attributes, and small Rust declarations. Compiletest directives configure the mode and environment: `add-minicore`, `revisions: by_flag by_feature1 by_feature2 by_feature3`, `compile-flags: --target=x86_64-unknown-linux-gnu --crate-type=lib`, `needs-llvm-components: x86`, `[by_flag]compile-flags: -Zretpoline`, `[by_feature1]compile-flags: -Ctarget-feature=+retpoline-external-thunk`, `[by_feature2]compile-flags: -Ctarget-feature=+retpoline-indirect-branches`, `[by_feature3]compile-flags: -Ctarget-feature=+retpoline-indirect-calls`, `[by_flag]build-pass`, `[by_feature1]build-pass`, `[by_feature2]build-pass`, `[by_feature3]build-pass`, plus 1 more. Revision-specific expectations are used for `by_flag`, `by_feature1`, `by_feature2`, `by_feature3`. Rustc invocation integration is visible through `compile-flags: --target=x86_64-unknown-linux-gnu --crate-type=lib`, `[by_flag]compile-flags: -Zretpoline`, `[by_feature1]compile-flags: -Ctarget-feature=+retpoline-external-thunk`, `[by_feature2]compile-flags: -Ctarget-feature=+retpoline-indirect-branches`, `[by_feature3]compile-flags: -Ctarget-feature=+retpoline-indirect-calls`. Target-specific revisions and `needs-llvm-components` annotations keep the test tied to supported backend feature tables.

## Risks
compiletest directives are part of the behavior contract and can accidentally narrow or widen coverage; target tables, LLVM feature names, and ABI-compatibility rules are platform-sensitive.

## Test/Build Signals
Compiletest directives: `add-minicore`, `revisions: by_flag by_feature1 by_feature2 by_feature3`, `compile-flags: --target=x86_64-unknown-linux-gnu --crate-type=lib`, `needs-llvm-components: x86`, `[by_flag]compile-flags: -Zretpoline`, `[by_feature1]compile-flags: -Ctarget-feature=+retpoline-external-thunk`, `[by_feature2]compile-flags: -Ctarget-feature=+retpoline-indirect-branches`, `[by_feature3]compile-flags: -Ctarget-feature=+retpoline-indirect-calls`, `[by_flag]build-pass`, `[by_feature1]build-pass`, `[by_feature2]build-pass`, `[by_feature3]build-pass`, `ignore-backends: gcc`. Feature gates: `no_core`. Rustc/environment flags: `compile-flags: --target=x86_64-unknown-linux-gnu --crate-type=lib`, `[by_flag]compile-flags: -Zretpoline`, `[by_feature1]compile-flags: -Ctarget-feature=+retpoline-external-thunk`, `[by_feature2]compile-flags: -Ctarget-feature=+retpoline-indirect-branches`, `[by_feature3]compile-flags: -Ctarget-feature=+retpoline-indirect-calls`. Build signal: the test is expected to pass compiler checking/building without diagnostics.
