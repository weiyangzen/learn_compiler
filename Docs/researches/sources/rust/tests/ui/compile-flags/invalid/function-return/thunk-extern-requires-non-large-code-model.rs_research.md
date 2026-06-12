# Research: sources/rust/tests/ui/compile-flags/invalid/function-return/thunk-extern-requires-non-large-code-model.rs

## Purpose
This Rust UI test covers rustc command-line flag validation and compiletest flag handling. It is a compile-pass/run-pass regression fixture and primarily validates successful compilation or runtime assertions.

## Important APIs/Data Structures
- Functions and methods declared in the test: No named items in this category.
- Local types, traits, aliases, or unions: No named items in this category.
- Constants and statics: No named items in this category.
- Macro definitions: No named items in this category.
- The meaningful API surface is the rustc command-line interface encoded in compiletest directives.

## Control Flow
There is little runtime control flow; compiletest invokes rustc with the encoded directives and validates whether argument parsing accepts, rejects, or prints the requested compiler information.

## Dependencies
- Direct imports or extern crates: No direct imports or extern crates.
- Path modules or module declarations: No explicit helper modules.
- Harness/compiler dependencies: Rust UI compiletest harness; compiletest `//@` directives; nightly feature gates: no_core; rustc CLI option parser and compiletest invocation machinery.

## Integration Points
This report belongs to the Rust `tests/ui` compiletest surface, so the file integrates through source annotations rather than a library API. Compiletest directives configure the mode and environment: `revisions: small kernel medium large`, `needs-llvm-components: x86`, `compile-flags: --target x86_64-unknown-linux-gnu -Zfunction-return=thunk-extern`, `[small] check-pass`, `[small] compile-flags: -Ccode-model=small`, `[kernel] check-pass`, `[kernel] compile-flags: -Ccode-model=kernel`, `[medium] check-pass`, `[medium] compile-flags: -Ccode-model=medium`, `[large] check-fail`, plus 1 more. Revision-specific expectations are used for `small`, `kernel`, `medium`, `large`. Rustc invocation integration is visible through `compile-flags: --target x86_64-unknown-linux-gnu -Zfunction-return=thunk-extern`, `[small] compile-flags: -Ccode-model=small`, `[kernel] compile-flags: -Ccode-model=kernel`, `[medium] compile-flags: -Ccode-model=medium`, `[large] compile-flags: -Ccode-model=large`.

## Risks
compiletest directives are part of the behavior contract and can accidentally narrow or widen coverage; CLI option grouping and error messages are sensitive to rustc interface changes.

## Test/Build Signals
Compiletest directives: `revisions: small kernel medium large`, `needs-llvm-components: x86`, `compile-flags: --target x86_64-unknown-linux-gnu -Zfunction-return=thunk-extern`, `[small] check-pass`, `[small] compile-flags: -Ccode-model=small`, `[kernel] check-pass`, `[kernel] compile-flags: -Ccode-model=kernel`, `[medium] check-pass`, `[medium] compile-flags: -Ccode-model=medium`, `[large] check-fail`, `[large] compile-flags: -Ccode-model=large`. Feature gates: `no_core`. Rustc/environment flags: `compile-flags: --target x86_64-unknown-linux-gnu -Zfunction-return=thunk-extern`, `[small] compile-flags: -Ccode-model=small`, `[kernel] compile-flags: -Ccode-model=kernel`, `[medium] compile-flags: -Ccode-model=medium`, `[large] compile-flags: -Ccode-model=large`. Build signal: the test is expected to pass compiler checking/building without diagnostics.
