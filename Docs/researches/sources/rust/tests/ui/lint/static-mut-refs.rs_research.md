# Research: sources/rust/tests/ui/lint/static-mut-refs.rs

## Purpose
Validates a focused compiler lint scenario and its diagnostics in the Rust UI test harness. The source is expected to compile and run successfully. The filename topic is `static mut refs`, so the fixture should be read as a focused regression test rather than a reusable library module.

## Important APIs/Data Structures
functions `main`, `foo`; structs `TheStruct`, `MyStruct`; macros `bar`; consts `X`; statics `FOO`, `STATIC`, `X`, `Y`, `A`, `Z`. These items form the observable API/data surface for the UI harness and for any auxiliary crate consumers.

## Control Flow
`main` drives the test scenario by constructing the relevant expressions/items and triggering compile-time diagnostics or run-time assertions. Notable flow constructs include `unsafe` blocks or items.

## Dependencies
only the standard prelude and compiler UI harness conventions visible in this file.

## Integration Points
UI test directives configure the compile mode and expected harness behavior. It integrates with rustc lint registration, lint-level resolution, and diagnostic suggestion machinery.

## Risks
Unsafe constructs are intentional fixtures; simplifying them may remove the lint or codegen condition under test. Macro expansion spans and hygiene are part of the test surface, so refactors can move diagnostics. Lint level interactions (`allow`, `warn`, `deny`, `forbid`, `expect`) are often the regression target.

## Test/Build Signals
directives: revisions: e2021 e2024; [e2021] edition:2021; [e2021] run-pass; [e2024] edition:2024. no inline diagnostic annotations in this source. edition-sensitive: [e2021] edition:2021; [e2024] edition:2024. revisioned test: revisions: e2021 e2024.

## Source-Derived Notes
- Notable comments: Test `static_mut_refs` lint. | [e2021]~^ WARN creating a mutable reference to mutable static [static_mut_refs] | [e2024]~^^ ERROR creating a mutable reference to mutable static [static_mut_refs].
- Lint/topic tokens seen in source: `static_mut_refs`.
- Macro calls present: `macro_rules`, `format`, `bar`.
