# Research: sources/rust/tests/ui/lto/lto-duplicate-symbols.rs

## Purpose
Validates link-time-optimization configuration or cross-crate codegen behavior using Rust UI test directives. The harness expectations are mostly implicit in compile outcome and source-level attributes. The filename topic is `lto duplicate symbols`, so the fixture should be read as a focused regression test rather than a reusable library module.

## Important APIs/Data Structures
functions `main`. These items form the observable API/data surface for the UI harness and for any auxiliary crate consumers.

## Control Flow
`main` drives the test scenario by constructing the relevant expressions/items and triggering compile-time diagnostics or run-time assertions. There is little dynamic control flow; the important behavior is in parsing, lint collection, type checking, or codegen of the declared items.

## Dependencies
extern crates `lto_duplicate_symbols1`, `lto_duplicate_symbols2`; test directives `aux-build:lto-duplicate-symbols1.rs`, `aux-build:lto-duplicate-symbols2.rs`, `compile-flags: -C lto`, `ignore-backends: gcc`.

## Integration Points
UI test directives configure the compile mode and expected harness behavior. Inline `//~` annotations bind diagnostics to specific spans in compiletest. External crate declarations create cross-crate boundaries for lint, macro, or LTO behavior. It integrates with codegen/linker paths, rlib/dylib handling, and LTO mode selection.

## Risks
Diagnostic wording or span changes can require expectation updates even when compiler behavior remains correct. Changing compile flags, revisions, or auxiliary build directives can silently change which compiler phase is exercised. The case may be sensitive to platform, linker, target-feature, or codegen-unit behavior.

## Test/Build Signals
directives: build-fail; aux-build:lto-duplicate-symbols1.rs; aux-build:lto-duplicate-symbols2.rs; compile-flags: -C lto; no-prefer-dynamic; normalize-stderr: "lto-duplicate-symbols2\.lto_duplicate_symbols2\.[0-9a-zA-Z]+-cgu" -> "lto-duplicate-symbols2.lto_duplicate_symbols2.HASH-cgu"; ignore-backends: gcc. inline diagnostics: ERROR=1, WARN=1.

## Source-Derived Notes
- The file is intentionally compact; its path, attributes, and compiletest directives carry most of the test intent.
