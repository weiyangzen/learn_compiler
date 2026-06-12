# Research: sources/rust/tests/ui/target_modifiers/incompatible_softfloat_targets.rs

## Purpose
This Rust UI fixture covers target modifier flag validation and incompatibility diagnostics. It is a UI compiletest test and primarily validates successful compilation, emitted artifacts, or runtime assertions.

## Important APIs/Data Structures
- Functions and methods declared in the test: No named items in this category.
- Local types, traits, aliases, or unions: No named items in this category.
- Constants and statics: No named items in this category.
- Macro definitions: No named items in this category.

## Control Flow
The main path is compiler configuration: compiletest passes target flags or revisions, rustc validates feature availability and ABI compatibility, and only small item bodies are needed to attach attributes or force code generation.

## Dependencies
- Direct imports or extern crates: `enabled_softfloat`, `disabled_softfloat`.
- Path modules or module declarations: No explicit helper modules.
- Harness/compiler dependencies: Rust UI compiletest harness; compiletest directives; auxiliary crates: disabled_softfloat.rs, enabled_softfloat.rs; nightly feature gates: no_core; target specification tables, LLVM component availability, and rustc target option validation.

## Integration Points
The file integrates through the Rust `tests/ui` compiletest surface, with behavior encoded in source annotations, attributes, and small Rust declarations. Compiletest directives configure the mode and environment: `add-minicore`, `aux-build: disabled_softfloat.rs`, `aux-build: enabled_softfloat.rs`, `revisions: disable-softfloat enable-softfloat`, `check-fail`, `[enable-softfloat] compile-flags: --target=s390x-unknown-none-softfloat`, `[enable-softfloat] needs-llvm-components: systemz`, `[disable-softfloat] compile-flags: --target=s390x-unknown-linux-gnu`, `[disable-softfloat] needs-llvm-components: systemz`, `ignore-backends: gcc`. Revision-specific expectations are used for `disable-softfloat`, `enable-softfloat`. Auxiliary build integration depends on `disabled_softfloat.rs`, `enabled_softfloat.rs`. Rustc invocation integration is visible through `[enable-softfloat] compile-flags: --target=s390x-unknown-none-softfloat`, `[disable-softfloat] compile-flags: --target=s390x-unknown-linux-gnu`.

## Risks
compiletest directives are part of the behavior contract and can accidentally narrow or widen coverage; auxiliary crate changes can alter the visible cross-crate behavior under test; target tables, LLVM feature names, and ABI-compatibility rules are platform-sensitive.

## Test/Build Signals
Compiletest directives: `add-minicore`, `aux-build: disabled_softfloat.rs`, `aux-build: enabled_softfloat.rs`, `revisions: disable-softfloat enable-softfloat`, `check-fail`, `[enable-softfloat] compile-flags: --target=s390x-unknown-none-softfloat`, `[enable-softfloat] needs-llvm-components: systemz`, `[disable-softfloat] compile-flags: --target=s390x-unknown-linux-gnu`, `[disable-softfloat] needs-llvm-components: systemz`, `ignore-backends: gcc`. Feature gates: `no_core`. Rustc/environment flags: `[enable-softfloat] compile-flags: --target=s390x-unknown-none-softfloat`, `[disable-softfloat] compile-flags: --target=s390x-unknown-linux-gnu`. Build signal: compiletest compares the compiler outcome and any associated baseline for this source.
