# Research: sources/rust/tests/ui/target-feature/tied-features-cli.rs

## Purpose
This Rust UI fixture covers target_feature attribute, cfg, and target flag validation. It is a UI compiletest test centered on `main` and primarily validates successful compilation, emitted artifacts, or runtime assertions.

## Important APIs/Data Structures
- Functions and methods declared in the test: `main`.
- Local types, traits, aliases, or unions: No named items in this category.
- Constants and statics: No named items in this category.
- Macro definitions: No named items in this category.
- Target-feature APIs are exercised through `#[target_feature]`, `cfg(target_feature)`, target-specific feature gates, and rustc `-C target-feature` flags.

## Control Flow
The main path is compiler configuration: compiletest passes target flags or revisions, rustc validates feature availability and ABI compatibility, and only small item bodies are needed to attach attributes or force code generation.

## Dependencies
- Direct imports or extern crates: `minicore::*`, `minicore`.
- Path modules or module declarations: No explicit helper modules.
- Harness/compiler dependencies: Rust UI compiletest harness; compiletest directives; nightly feature gates: no_core; target specification tables, LLVM component availability, and rustc target option validation.

## Integration Points
The file integrates through the Rust `tests/ui` compiletest surface, with behavior encoded in source annotations, attributes, and small Rust declarations. Compiletest directives configure the mode and environment: `revisions: one two three four`, `compile-flags: --crate-type=rlib --target=aarch64-unknown-linux-gnu`, `needs-llvm-components: aarch64`, `[one] check-fail`, `[one] compile-flags: -C target-feature=+paca`, `[two] check-fail`, `[two] compile-flags: -C target-feature=-pacg,+pacg`, `[three] check-fail`, `[three] compile-flags: -C target-feature=+paca,+pacg,-paca`, `[four] build-pass`, `[four] compile-flags: -C target-feature=-paca,+pacg -C target-feature=+paca`, `ignore-backends: gcc`, plus 2 more. Revision-specific expectations are used for `one`, `two`, `three`, `four`. Rustc invocation integration is visible through `compile-flags: --crate-type=rlib --target=aarch64-unknown-linux-gnu`, `[one] compile-flags: -C target-feature=+paca`, `[two] compile-flags: -C target-feature=-pacg,+pacg`, `[three] compile-flags: -C target-feature=+paca,+pacg,-paca`, `[four] compile-flags: -C target-feature=-paca,+pacg -C target-feature=+paca`, `minicore-compile-flags: -C target-feature=-pacg,-paca`. Target-specific revisions and `needs-llvm-components` annotations keep the test tied to supported backend feature tables.

## Risks
compiletest directives are part of the behavior contract and can accidentally narrow or widen coverage; target tables, LLVM feature names, and ABI-compatibility rules are platform-sensitive.

## Test/Build Signals
Compiletest directives: `revisions: one two three four`, `compile-flags: --crate-type=rlib --target=aarch64-unknown-linux-gnu`, `needs-llvm-components: aarch64`, `[one] check-fail`, `[one] compile-flags: -C target-feature=+paca`, `[two] check-fail`, `[two] compile-flags: -C target-feature=-pacg,+pacg`, `[three] check-fail`, `[three] compile-flags: -C target-feature=+paca,+pacg,-paca`, `[four] build-pass`, `[four] compile-flags: -C target-feature=-paca,+pacg -C target-feature=+paca`, `ignore-backends: gcc`, `add-minicore`, `minicore-compile-flags: -C target-feature=-pacg,-paca`. Feature gates: `no_core`. Rustc/environment flags: `compile-flags: --crate-type=rlib --target=aarch64-unknown-linux-gnu`, `[one] compile-flags: -C target-feature=+paca`, `[two] compile-flags: -C target-feature=-pacg,+pacg`, `[three] compile-flags: -C target-feature=+paca,+pacg,-paca`, `[four] compile-flags: -C target-feature=-paca,+pacg -C target-feature=+paca`, `minicore-compile-flags: -C target-feature=-pacg,-paca`. Build signal: the test is expected to pass compiler checking/building without diagnostics.
