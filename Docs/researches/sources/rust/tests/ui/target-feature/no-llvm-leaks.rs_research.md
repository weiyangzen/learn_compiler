# Research: sources/rust/tests/ui/target-feature/no-llvm-leaks.rs

## Purpose
This Rust UI fixture covers target_feature attribute, cfg, and target flag validation. It is a build-pass test centered on `unreachable`, `do_or_die`, `check_aarch64`, `check_x86_64` and primarily validates successful compilation, emitted artifacts, or runtime assertions.

## Important APIs/Data Structures
- Functions and methods declared in the test: `unreachable`, `do_or_die`, `check_aarch64`, `check_x86_64`.
- Local types, traits, aliases, or unions: No named items in this category.
- Constants and statics: `_`.
- Macro definitions: `cfg`, `assert`.
- Attributes that shape the test surface: `stable(feature = "test", since = "1.0.0")`, `rustc_const_stable(feature = "test", since = "1.0.0")`, `rustc_intrinsic`, `rustc_builtin_macro`, `cfg(target_arch = "aarch64")`, `expect(unexpected_cfgs)`, `cfg(target_arch = "x86_64")`.
- Conditional compilation expressions: `target_arch = "aarch64"`, `target_arch = "x86_64"`, `target_feature = "neon"`, `not(target_feature = "fp-armv8"`, `target_feature = "fhm"`, `not(target_feature = "fp16fml"`, `target_feature = "fp16"`, `not(target_feature = "fullfp16"`, plus 4 more.
- Target-feature APIs are exercised through `#[target_feature]`, `cfg(target_feature)`, target-specific feature gates, and rustc `-C target-feature` flags.

## Control Flow
The main path is compiler configuration: compiletest passes target flags or revisions, rustc validates feature availability and ABI compatibility, and only small item bodies are needed to attach attributes or force code generation.

## Dependencies
- Direct imports or extern crates: `minicore::*`, `minicore`.
- Path modules or module declarations: No explicit helper modules.
- Harness/compiler dependencies: Rust UI compiletest harness; compiletest directives; nightly feature gates: intrinsics, rustc_attrs, no_core, staged_api; target specification tables, LLVM component availability, and rustc target option validation.

## Integration Points
The file integrates through the Rust `tests/ui` compiletest surface, with behavior encoded in source annotations, attributes, and small Rust declarations. Compiletest directives configure the mode and environment: `add-minicore`, `revisions: aarch64 x86-64`, `[aarch64] compile-flags: -Ctarget-feature=+neon,+fp16,+fhm --target=aarch64-unknown-linux-gnu`, `[aarch64] needs-llvm-components: aarch64`, `[aarch64] ignore-backends: gcc`, `[x86-64] compile-flags: -Ctarget-feature=+sse4.2,+rdrand --target=x86_64-unknown-linux-gnu`, `[x86-64] needs-llvm-components: x86`, `build-pass`. Revision-specific expectations are used for `aarch64`, `x86-64`. Rustc invocation integration is visible through `[aarch64] compile-flags: -Ctarget-feature=+neon,+fp16,+fhm --target=aarch64-unknown-linux-gnu`, `[x86-64] compile-flags: -Ctarget-feature=+sse4.2,+rdrand --target=x86_64-unknown-linux-gnu`. Target-specific revisions and `needs-llvm-components` annotations keep the test tied to supported backend feature tables.

## Risks
compiletest directives are part of the behavior contract and can accidentally narrow or widen coverage; target tables, LLVM feature names, and ABI-compatibility rules are platform-sensitive.

## Test/Build Signals
Compiletest directives: `add-minicore`, `revisions: aarch64 x86-64`, `[aarch64] compile-flags: -Ctarget-feature=+neon,+fp16,+fhm --target=aarch64-unknown-linux-gnu`, `[aarch64] needs-llvm-components: aarch64`, `[aarch64] ignore-backends: gcc`, `[x86-64] compile-flags: -Ctarget-feature=+sse4.2,+rdrand --target=x86_64-unknown-linux-gnu`, `[x86-64] needs-llvm-components: x86`, `build-pass`. Feature gates: `intrinsics`, `rustc_attrs`, `no_core`, `staged_api`. Rustc/environment flags: `[aarch64] compile-flags: -Ctarget-feature=+neon,+fp16,+fhm --target=aarch64-unknown-linux-gnu`, `[x86-64] compile-flags: -Ctarget-feature=+sse4.2,+rdrand --target=x86_64-unknown-linux-gnu`. Build signal: the test is expected to pass compiler checking/building without diagnostics.
