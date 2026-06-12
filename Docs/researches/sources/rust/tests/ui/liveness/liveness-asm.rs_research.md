# Research: sources/rust/tests/ui/liveness/liveness-asm.rs

## Purpose
Exercises liveness, move, assignment, and use-after-control-flow analysis in a small UI test case. The source is expected to type-check/compile without diagnostics at the checked level. The filename topic is `liveness asm`, so the fixture should be read as a focused regression test rather than a reusable library module.

## Important APIs/Data Structures
functions `f1`, `f2`, `f3`, `f4`, `f5`, `f6`, `main`; structs `S`; consts `u8`; lint attributes `allow(dead_code)`, `warn(unused_assignments)`, `warn(unused_variables)`. These items form the observable API/data surface for the UI harness and for any auxiliary crate consumers.

## Control Flow
`main` drives the test scenario by constructing the relevant expressions/items and triggering compile-time diagnostics or run-time assertions. Notable flow constructs include `unsafe` blocks or items, inline assembly.

## Dependencies
imports `std::arch::asm`; test directives `only-x86_64`.

## Integration Points
UI test directives configure the compile mode and expected harness behavior. Inline `//~` annotations bind diagnostics to specific spans in compiletest. It integrates with HIR/MIR control-flow analysis and borrow/type checking.

## Risks
Diagnostic wording or span changes can require expectation updates even when compiler behavior remains correct. Changing compile flags, revisions, or auxiliary build directives can silently change which compiler phase is exercised. Unsafe constructs are intentional fixtures; simplifying them may remove the lint or codegen condition under test. Macro expansion spans and hygiene are part of the test surface, so refactors can move diagnostics.

## Test/Build Signals
directives: only-x86_64; check-pass. inline diagnostics: WARN=2.

## Source-Derived Notes
- Notable comments: Ensure inout asm! operands are marked as used by the liveness pass | Test the single inout case | Test the split inout case.
- Lint/topic tokens seen in source: `unused`, `unused_variables`, `dead_code`, `unused_assignments`.
- Macro calls present: `asm`.
