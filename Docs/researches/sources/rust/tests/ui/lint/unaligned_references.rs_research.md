# Research: sources/rust/tests/ui/lint/unaligned_references.rs

## Purpose
Validates a focused compiler lint scenario and its diagnostics in the Rust UI test harness. Inline expectation comments mark the diagnostics that make the test meaningful. The filename topic is `unaligned references`, so the fixture should be read as a focused regression test rather than a reusable library module.

## Important APIs/Data Structures
functions `evil`, `packed_dyn`, `packed_slice_behind_alias`, `main`, `drop`; structs `Good`, `Packed2`, `Unaligned`, `let`, `W`, `U16`, `HasDrop`, `Wrapper`, `Wrapper2`, `with`; traits `Foo`, `Mirror`; consts `_`; statics `u64`; 4 impl block(s); lint attributes `allow(unused)`. These items form the observable API/data surface for the UI harness and for any auxiliary crate consumers.

## Control Flow
`main` drives the test scenario by constructing the relevant expressions/items and triggering compile-time diagnostics or run-time assertions. Notable flow constructs include `for` loops, `if`/`else` branches, `unsafe` blocks or items.

## Dependencies
imports `std::fmt::Debug`, `std::mem::ManuallyDrop`; test directives `ignore-compare-mode-next-solver (explicit revisions)`, `[next] compile-flags: -Znext-solver`.

## Integration Points
UI test directives configure the compile mode and expected harness behavior. Inline `//~` annotations bind diagnostics to specific spans in compiletest. It integrates with rustc lint registration, lint-level resolution, and diagnostic suggestion machinery.

## Risks
Diagnostic wording or span changes can require expectation updates even when compiler behavior remains correct. Changing compile flags, revisions, or auxiliary build directives can silently change which compiler phase is exercised. Unsafe constructs are intentional fixtures; simplifying them may remove the lint or codegen condition under test. Macro expansion spans and hygiene are part of the test surface, so refactors can move diagnostics. Lint level interactions (`allow`, `warn`, `deny`, `forbid`, `expect`) are often the regression target.

## Test/Build Signals
directives: revisions: current next; ignore-compare-mode-next-solver (explicit revisions); [next] compile-flags: -Znext-solver. inline diagnostics: ERROR=13. revisioned test: revisions: current next.

## Source-Derived Notes
- Notable comments: Test for #108122 | Test for #115396 | Even if the actual alignment is 1, we cannot know that when looking at `dyn Debug.`.
- Lint/topic tokens seen in source: `unaligned_references`, `unused`.
- Macro calls present: `println`, `error`, `that`.
