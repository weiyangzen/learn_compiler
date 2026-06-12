# Research: sources/rust/tests/ui/target-cpu/explicit-target-cpu.rs

## Purpose
This Rust UI fixture covers target-cpu option validation and diagnostics. It is a UI compiletest test centered on `foo`, `PointeeSized`, `MetaSized`, `Sized` and primarily validates successful compilation, emitted artifacts, or runtime assertions.

## Important APIs/Data Structures
- Functions and methods declared in the test: `foo`.
- Local types, traits, aliases, or unions: `PointeeSized`, `MetaSized`, `Sized`.
- Constants and statics: No named items in this category.
- Macro definitions: No named items in this category.

## Control Flow
The main path is compiler configuration: compiletest passes target flags or revisions, rustc validates feature availability and ABI compatibility, and only small item bodies are needed to attach attributes or force code generation.

## Dependencies
- Direct imports or extern crates: No direct imports or extern crates.
- Path modules or module declarations: No explicit helper modules.
- Harness/compiler dependencies: Rust UI compiletest harness; compiletest directives; nightly feature gates: no_core, lang_items; target specification tables, LLVM component availability, and rustc target option validation.

## Integration Points
The file integrates through the Rust `tests/ui` compiletest surface, with behavior encoded in source annotations, attributes, and small Rust declarations. Compiletest directives configure the mode and environment: `revisions: amdgcn_nocpu amdgcn_cpu`, `[amdgcn_nocpu] compile-flags: --target=amdgcn-amd-amdhsa`, `[amdgcn_nocpu] needs-llvm-components: amdgpu`, `[amdgcn_nocpu] build-fail`, `[amdgcn_cpu] compile-flags: --target=amdgcn-amd-amdhsa`, `[amdgcn_cpu] needs-llvm-components: amdgpu`, `[amdgcn_cpu] compile-flags: -Ctarget-cpu=gfx900`, `[amdgcn_cpu] build-pass`, `revisions: avr_nocpu avr_cpu`, `[avr_nocpu] compile-flags: --target=avr-none`, `[avr_nocpu] needs-llvm-components: avr`, `[avr_nocpu] build-fail`, plus 5 more. Revision-specific expectations are used for `amdgcn_nocpu`, `amdgcn_cpu`, `avr_nocpu`, `avr_cpu`. Rustc invocation integration is visible through `[amdgcn_nocpu] compile-flags: --target=amdgcn-amd-amdhsa`, `[amdgcn_cpu] compile-flags: --target=amdgcn-amd-amdhsa`, `[amdgcn_cpu] compile-flags: -Ctarget-cpu=gfx900`, `[avr_nocpu] compile-flags: --target=avr-none`, `[avr_cpu] compile-flags: --target=avr-none`, `[avr_cpu] compile-flags: -Ctarget-cpu=atmega328p`.

## Risks
compiletest directives are part of the behavior contract and can accidentally narrow or widen coverage; target tables, LLVM feature names, and ABI-compatibility rules are platform-sensitive.

## Test/Build Signals
Compiletest directives: `revisions: amdgcn_nocpu amdgcn_cpu`, `[amdgcn_nocpu] compile-flags: --target=amdgcn-amd-amdhsa`, `[amdgcn_nocpu] needs-llvm-components: amdgpu`, `[amdgcn_nocpu] build-fail`, `[amdgcn_cpu] compile-flags: --target=amdgcn-amd-amdhsa`, `[amdgcn_cpu] needs-llvm-components: amdgpu`, `[amdgcn_cpu] compile-flags: -Ctarget-cpu=gfx900`, `[amdgcn_cpu] build-pass`, `revisions: avr_nocpu avr_cpu`, `[avr_nocpu] compile-flags: --target=avr-none`, `[avr_nocpu] needs-llvm-components: avr`, `[avr_nocpu] build-fail`, `[avr_cpu] compile-flags: --target=avr-none`, `[avr_cpu] needs-llvm-components: avr`, plus 3 more. Feature gates: `no_core`, `lang_items`. Rustc/environment flags: `[amdgcn_nocpu] compile-flags: --target=amdgcn-amd-amdhsa`, `[amdgcn_cpu] compile-flags: --target=amdgcn-amd-amdhsa`, `[amdgcn_cpu] compile-flags: -Ctarget-cpu=gfx900`, `[avr_nocpu] compile-flags: --target=avr-none`, `[avr_cpu] compile-flags: --target=avr-none`, `[avr_cpu] compile-flags: -Ctarget-cpu=atmega328p`. Build signal: the test is expected to pass compiler checking/building without diagnostics.
