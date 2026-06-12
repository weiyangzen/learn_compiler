# Research: sources/rust/tests/ui/target-feature/abi-required-target-feature-flag-disable.rs

## Purpose
This Rust UI fixture covers target_feature attribute, cfg, and target flag validation. It is a build-pass test and primarily validates successful compilation, emitted artifacts, or runtime assertions.

## Important APIs/Data Structures
- Functions and methods declared in the test: No named items in this category.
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
The file integrates through the Rust `tests/ui` compiletest surface, with behavior encoded in source annotations, attributes, and small Rust declarations. Compiletest directives configure the mode and environment: `compile-flags: --crate-type=lib`, `revisions: x86 x86-implied aarch64 riscv loongarch`, `[x86] compile-flags: --target=x86_64-unknown-linux-gnu -Ctarget-feature=-x87`, `[x86] needs-llvm-components: x86`, `[x86-implied] compile-flags: --target=x86_64-unknown-linux-gnu -Ctarget-feature=-sse`, `[x86-implied] needs-llvm-components: x86`, `[aarch64] compile-flags: --target=aarch64-unknown-linux-gnu -Ctarget-feature=-neon`, `[aarch64] needs-llvm-components: aarch64`, `[riscv] compile-flags: --target=riscv64gc-unknown-none-elf -Ctarget-feature=-d`, `[riscv] needs-llvm-components: riscv`, `[loongarch] compile-flags: --target=loongarch64-unknown-none -Ctarget-feature=-d`, `[loongarch] needs-llvm-components: loongarch`, plus 4 more. Revision-specific expectations are used for `x86`, `x86-implied`, `aarch64`, `riscv`, `loongarch`. Rustc invocation integration is visible through `compile-flags: --crate-type=lib`, `[x86] compile-flags: --target=x86_64-unknown-linux-gnu -Ctarget-feature=-x87`, `[x86-implied] compile-flags: --target=x86_64-unknown-linux-gnu -Ctarget-feature=-sse`, `[aarch64] compile-flags: --target=aarch64-unknown-linux-gnu -Ctarget-feature=-neon`, `[riscv] compile-flags: --target=riscv64gc-unknown-none-elf -Ctarget-feature=-d`, `[loongarch] compile-flags: --target=loongarch64-unknown-none -Ctarget-feature=-d`. Target-specific revisions and `needs-llvm-components` annotations keep the test tied to supported backend feature tables.

## Risks
compiletest directives are part of the behavior contract and can accidentally narrow or widen coverage; target tables, LLVM feature names, and ABI-compatibility rules are platform-sensitive.

## Test/Build Signals
Compiletest directives: `compile-flags: --crate-type=lib`, `revisions: x86 x86-implied aarch64 riscv loongarch`, `[x86] compile-flags: --target=x86_64-unknown-linux-gnu -Ctarget-feature=-x87`, `[x86] needs-llvm-components: x86`, `[x86-implied] compile-flags: --target=x86_64-unknown-linux-gnu -Ctarget-feature=-sse`, `[x86-implied] needs-llvm-components: x86`, `[aarch64] compile-flags: --target=aarch64-unknown-linux-gnu -Ctarget-feature=-neon`, `[aarch64] needs-llvm-components: aarch64`, `[riscv] compile-flags: --target=riscv64gc-unknown-none-elf -Ctarget-feature=-d`, `[riscv] needs-llvm-components: riscv`, `[loongarch] compile-flags: --target=loongarch64-unknown-none -Ctarget-feature=-d`, `[loongarch] needs-llvm-components: loongarch`, `build-pass`, `normalize-stderr: "\n[^\n]*(target-abi|lp64f)[^\n]*" -> ""`, plus 2 more. Feature gates: `no_core`. Rustc/environment flags: `compile-flags: --crate-type=lib`, `[x86] compile-flags: --target=x86_64-unknown-linux-gnu -Ctarget-feature=-x87`, `[x86-implied] compile-flags: --target=x86_64-unknown-linux-gnu -Ctarget-feature=-sse`, `[aarch64] compile-flags: --target=aarch64-unknown-linux-gnu -Ctarget-feature=-neon`, `[riscv] compile-flags: --target=riscv64gc-unknown-none-elf -Ctarget-feature=-d`, `[loongarch] compile-flags: --target=loongarch64-unknown-none -Ctarget-feature=-d`. Build signal: the test is expected to pass compiler checking/building without diagnostics.
