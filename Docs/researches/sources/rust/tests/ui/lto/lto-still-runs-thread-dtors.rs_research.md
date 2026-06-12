# Research: sources/rust/tests/ui/lto/lto-still-runs-thread-dtors.rs

## Purpose
Validates link-time-optimization configuration or cross-crate codegen behavior using Rust UI test directives. The source is expected to compile and run successfully. The filename topic is `lto still runs thread dtors`, so the fixture should be read as a focused regression test rather than a reusable library module.

## Important APIs/Data Structures
functions `drop`, `main`; structs `Foo`; statics `HIT`, `A`; 1 impl block(s); lint attributes `allow(static_mut_refs)`. These items form the observable API/data surface for the UI harness and for any auxiliary crate consumers.

## Control Flow
`main` drives the test scenario by constructing the relevant expressions/items and triggering compile-time diagnostics or run-time assertions. Notable flow constructs include `for` loops, `unsafe` blocks or items.

## Dependencies
imports `std::thread`; test directives `compile-flags: -C lto`, `needs-threads`, `ignore-backends: gcc`.

## Integration Points
UI test directives configure the compile mode and expected harness behavior. It integrates with codegen/linker paths, rlib/dylib handling, and LTO mode selection.

## Risks
Changing compile flags, revisions, or auxiliary build directives can silently change which compiler phase is exercised. Unsafe constructs are intentional fixtures; simplifying them may remove the lint or codegen condition under test. Macro expansion spans and hygiene are part of the test surface, so refactors can move diagnostics. The case may be sensitive to platform, linker, target-feature, or codegen-unit behavior.

## Test/Build Signals
directives: run-pass; compile-flags: -C lto; no-prefer-dynamic; needs-threads; ignore-backends: gcc. no inline diagnostic annotations in this source.

## Source-Derived Notes
- Notable comments: FIXME(static_mut_refs): this could use an atomic.
- Lint/topic tokens seen in source: `static_mut_refs`.
- Macro calls present: `thread_local`, `assert_eq`.
