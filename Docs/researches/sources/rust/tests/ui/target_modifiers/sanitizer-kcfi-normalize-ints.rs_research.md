# Research: sources/rust/tests/ui/target_modifiers/sanitizer-kcfi-normalize-ints.rs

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
- Direct imports or extern crates: `kcfi_normalize_ints`.
- Path modules or module declarations: No explicit helper modules.
- Harness/compiler dependencies: Rust UI compiletest harness; compiletest directives; auxiliary crates: kcfi-normalize-ints.rs; nightly feature gates: no_core; target specification tables, LLVM component availability, and rustc target option validation.

## Integration Points
The file integrates through the Rust `tests/ui` compiletest surface, with behavior encoded in source annotations, attributes, and small Rust declarations. Compiletest directives configure the mode and environment: `needs-sanitizer-kcfi`, `aux-build:kcfi-normalize-ints.rs`, `compile-flags: -Cpanic=abort`, `revisions: ok wrong_flag wrong_sanitizer`, `[ok] compile-flags: -Zsanitizer=kcfi -Zsanitizer-cfi-normalize-integers`, `[wrong_flag] compile-flags: -Zsanitizer=kcfi`, `[ok] check-pass`. Revision-specific expectations are used for `ok`, `wrong_flag`, `wrong_sanitizer`. Auxiliary build integration depends on `kcfi-normalize-ints.rs`. Rustc invocation integration is visible through `compile-flags: -Cpanic=abort`, `[ok] compile-flags: -Zsanitizer=kcfi -Zsanitizer-cfi-normalize-integers`, `[wrong_flag] compile-flags: -Zsanitizer=kcfi`.

## Risks
compiletest directives are part of the behavior contract and can accidentally narrow or widen coverage; auxiliary crate changes can alter the visible cross-crate behavior under test; target tables, LLVM feature names, and ABI-compatibility rules are platform-sensitive.

## Test/Build Signals
Compiletest directives: `needs-sanitizer-kcfi`, `aux-build:kcfi-normalize-ints.rs`, `compile-flags: -Cpanic=abort`, `revisions: ok wrong_flag wrong_sanitizer`, `[ok] compile-flags: -Zsanitizer=kcfi -Zsanitizer-cfi-normalize-integers`, `[wrong_flag] compile-flags: -Zsanitizer=kcfi`, `[ok] check-pass`. Feature gates: `no_core`. Rustc/environment flags: `compile-flags: -Cpanic=abort`, `[ok] compile-flags: -Zsanitizer=kcfi -Zsanitizer-cfi-normalize-integers`, `[wrong_flag] compile-flags: -Zsanitizer=kcfi`. Build signal: the test is expected to pass compiler checking/building without diagnostics.
