# Research: sources/rust/tests/ui/compile-flags/invalid/branch-protection-missing-pac-ret.rs

## Purpose
This Rust UI test covers rustc command-line flag validation and compiletest flag handling. It is a diagnostic regression fixture centered on `PointeeSized`, `MetaSized`, `Sized` and primarily validates successful compilation or runtime assertions.

## Important APIs/Data Structures
- Functions and methods declared in the test: No named items in this category.
- Local types, traits, aliases, or unions: `PointeeSized`, `MetaSized`, `Sized`.
- Constants and statics: No named items in this category.
- Macro definitions: No named items in this category.
- The meaningful API surface is the rustc command-line interface encoded in compiletest directives.

## Control Flow
There is little runtime control flow; compiletest invokes rustc with the encoded directives and validates whether argument parsing accepts, rejects, or prints the requested compiler information.

## Dependencies
- Direct imports or extern crates: No direct imports or extern crates.
- Path modules or module declarations: No explicit helper modules.
- Harness/compiler dependencies: Rust UI compiletest harness; compiletest `//@` directives; nightly feature gates: no_core, lang_items; rustc CLI option parser and compiletest invocation machinery.

## Integration Points
This report belongs to the Rust `tests/ui` compiletest surface, so the file integrates through source annotations rather than a library API. Compiletest directives configure the mode and environment: `revisions: BADFLAGS BADFLAGSPC BADTARGET`, `[BADFLAGS] compile-flags: --target=aarch64-unknown-linux-gnu -Zbranch-protection=leaf`, `[BADFLAGS] check-fail`, `[BADFLAGS] needs-llvm-components: aarch64`, `[BADFLAGSPC] compile-flags: --target=aarch64-unknown-linux-gnu -Zbranch-protection=pc`, `[BADFLAGSPC] check-fail`, `[BADFLAGSPC] needs-llvm-components: aarch64`, `[BADTARGET] compile-flags: --target=x86_64-unknown-linux-gnu -Zbranch-protection=bti`, `[BADTARGET] check-fail`, `[BADTARGET] needs-llvm-components: x86`. Revision-specific expectations are used for `BADFLAGS`, `BADFLAGSPC`, `BADTARGET`. Rustc invocation integration is visible through `[BADFLAGS] compile-flags: --target=aarch64-unknown-linux-gnu -Zbranch-protection=leaf`, `[BADFLAGSPC] compile-flags: --target=aarch64-unknown-linux-gnu -Zbranch-protection=pc`, `[BADTARGET] compile-flags: --target=x86_64-unknown-linux-gnu -Zbranch-protection=bti`.

## Risks
compiletest directives are part of the behavior contract and can accidentally narrow or widen coverage; CLI option grouping and error messages are sensitive to rustc interface changes.

## Test/Build Signals
Compiletest directives: `revisions: BADFLAGS BADFLAGSPC BADTARGET`, `[BADFLAGS] compile-flags: --target=aarch64-unknown-linux-gnu -Zbranch-protection=leaf`, `[BADFLAGS] check-fail`, `[BADFLAGS] needs-llvm-components: aarch64`, `[BADFLAGSPC] compile-flags: --target=aarch64-unknown-linux-gnu -Zbranch-protection=pc`, `[BADFLAGSPC] check-fail`, `[BADFLAGSPC] needs-llvm-components: aarch64`, `[BADTARGET] compile-flags: --target=x86_64-unknown-linux-gnu -Zbranch-protection=bti`, `[BADTARGET] check-fail`, `[BADTARGET] needs-llvm-components: x86`. Feature gates: `no_core`, `lang_items`. Rustc/environment flags: `[BADFLAGS] compile-flags: --target=aarch64-unknown-linux-gnu -Zbranch-protection=leaf`, `[BADFLAGSPC] compile-flags: --target=aarch64-unknown-linux-gnu -Zbranch-protection=pc`, `[BADTARGET] compile-flags: --target=x86_64-unknown-linux-gnu -Zbranch-protection=bti`. Build signal: compiletest compares the compiler outcome and any external `.stderr`/`.stdout` baseline associated with the file.
