# Research: sources/rust/tests/ui/target_modifiers/sanitizers-safestack-and-kcfi.rs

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
- Direct imports or extern crates: `safestack_and_kcfi`.
- Path modules or module declarations: No explicit helper modules.
- Harness/compiler dependencies: Rust UI compiletest harness; compiletest directives; auxiliary crates: safestack-and-kcfi.rs; nightly feature gates: no_core; target specification tables, LLVM component availability, and rustc target option validation.

## Integration Points
The file integrates through the Rust `tests/ui` compiletest surface, with behavior encoded in source annotations, attributes, and small Rust declarations. Compiletest directives configure the mode and environment: `needs-sanitizer-kcfi`, `needs-sanitizer-safestack`, `aux-build:safestack-and-kcfi.rs`, `compile-flags: -Cpanic=abort`, `revisions: good good_reverted missed_safestack missed_kcfi missed_both`, `[good] compile-flags: -Zsanitizer=safestack,kcfi`, `[good_reverted] compile-flags: -Zsanitizer=kcfi,safestack`, `[missed_safestack] compile-flags: -Zsanitizer=kcfi`, `[missed_kcfi] compile-flags: -Zsanitizer=safestack`, `[good] check-pass`, `[good_reverted] check-pass`. Revision-specific expectations are used for `good`, `good_reverted`, `missed_safestack`, `missed_kcfi`, `missed_both`. Auxiliary build integration depends on `safestack-and-kcfi.rs`. Rustc invocation integration is visible through `compile-flags: -Cpanic=abort`, `[good] compile-flags: -Zsanitizer=safestack,kcfi`, `[good_reverted] compile-flags: -Zsanitizer=kcfi,safestack`, `[missed_safestack] compile-flags: -Zsanitizer=kcfi`, `[missed_kcfi] compile-flags: -Zsanitizer=safestack`.

## Risks
compiletest directives are part of the behavior contract and can accidentally narrow or widen coverage; auxiliary crate changes can alter the visible cross-crate behavior under test; target tables, LLVM feature names, and ABI-compatibility rules are platform-sensitive.

## Test/Build Signals
Compiletest directives: `needs-sanitizer-kcfi`, `needs-sanitizer-safestack`, `aux-build:safestack-and-kcfi.rs`, `compile-flags: -Cpanic=abort`, `revisions: good good_reverted missed_safestack missed_kcfi missed_both`, `[good] compile-flags: -Zsanitizer=safestack,kcfi`, `[good_reverted] compile-flags: -Zsanitizer=kcfi,safestack`, `[missed_safestack] compile-flags: -Zsanitizer=kcfi`, `[missed_kcfi] compile-flags: -Zsanitizer=safestack`, `[good] check-pass`, `[good_reverted] check-pass`. Feature gates: `no_core`. Rustc/environment flags: `compile-flags: -Cpanic=abort`, `[good] compile-flags: -Zsanitizer=safestack,kcfi`, `[good_reverted] compile-flags: -Zsanitizer=kcfi,safestack`, `[missed_safestack] compile-flags: -Zsanitizer=kcfi`, `[missed_kcfi] compile-flags: -Zsanitizer=safestack`. Build signal: the test is expected to pass compiler checking/building without diagnostics.
