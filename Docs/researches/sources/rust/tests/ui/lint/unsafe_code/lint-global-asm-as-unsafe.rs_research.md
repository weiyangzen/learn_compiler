# Research: sources/rust/tests/ui/lint/unsafe_code/lint-global-asm-as-unsafe.rs

## Purpose
Validates a focused compiler lint scenario and its diagnostics in the Rust UI test harness. Inline expectation comments mark the diagnostics that make the test meaningful. The filename topic is `lint global asm as unsafe`, so the fixture should be read as a focused regression test rather than a reusable library module.

## Important APIs/Data Structures
functions `main`; macros `unsafe_in_macro`; modules `allowed_unsafe`; lint attributes `deny(unsafe_code)`, `allow(unsafe_code)`. These items form the observable API/data surface for the UI harness and for any auxiliary crate consumers.

## Control Flow
`main` drives the test scenario by constructing the relevant expressions/items and triggering compile-time diagnostics or run-time assertions. Notable flow constructs include `unsafe` blocks or items, inline assembly.

## Dependencies
imports `std::arch::global_asm`; test directives `needs-asm-support`.

## Integration Points
UI test directives configure the compile mode and expected harness behavior. Inline `//~` annotations bind diagnostics to specific spans in compiletest. It integrates with rustc lint registration, lint-level resolution, and diagnostic suggestion machinery.

## Risks
Diagnostic wording or span changes can require expectation updates even when compiler behavior remains correct. Changing compile flags, revisions, or auxiliary build directives can silently change which compiler phase is exercised. Unsafe constructs are intentional fixtures; simplifying them may remove the lint or codegen condition under test. Macro expansion spans and hygiene are part of the test surface, so refactors can move diagnostics. Lint level interactions (`allow`, `warn`, `deny`, `forbid`, `expect`) are often the regression target.

## Test/Build Signals
directives: needs-asm-support. inline diagnostics: ERROR=2.

## Source-Derived Notes
- Lint/topic tokens seen in source: `unsafe_code`, `ed_unsafe`.
- Macro calls present: `global_asm`, `macro_rules`, `unsafe_in_macro`.
