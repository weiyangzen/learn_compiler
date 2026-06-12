# Research: sources/rust/tests/ui/lto/all-crates.rs

## Purpose
Validates link-time-optimization configuration or cross-crate codegen behavior using Rust UI test directives. The source is expected to compile and run successfully. The filename topic is `all crates`, so the fixture should be read as a focused regression test rather than a reusable library module.

## Important APIs/Data Structures
functions `main`. These items form the observable API/data surface for the UI harness and for any auxiliary crate consumers.

## Control Flow
`main` drives the test scenario by constructing the relevant expressions/items and triggering compile-time diagnostics or run-time assertions. There is little dynamic control flow; the important behavior is in parsing, lint collection, type checking, or codegen of the declared items.

## Dependencies
test directives `compile-flags: -Clto=thin`, `ignore-backends: gcc`.

## Integration Points
UI test directives configure the compile mode and expected harness behavior. It integrates with codegen/linker paths, rlib/dylib handling, and LTO mode selection.

## Risks
Changing compile flags, revisions, or auxiliary build directives can silently change which compiler phase is exercised. Macro expansion spans and hygiene are part of the test surface, so refactors can move diagnostics. The case may be sensitive to platform, linker, target-feature, or codegen-unit behavior.

## Test/Build Signals
directives: run-pass; compile-flags: -Clto=thin; no-prefer-dynamic; ignore-backends: gcc. no inline diagnostic annotations in this source.

## Source-Derived Notes
- Macro calls present: `println`, `hello`.
