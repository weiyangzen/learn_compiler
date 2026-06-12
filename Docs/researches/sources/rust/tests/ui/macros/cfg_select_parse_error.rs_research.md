# Research: sources/rust/tests/ui/macros/cfg_select_parse_error.rs

## Purpose
Covers macro parsing, expansion, hygiene, builtin macro behavior, or cross-crate macro integration in a UI test. Inline expectation comments mark the diagnostics that make the test meaningful. The filename topic is `cfg select parse error`, so the fixture should be read as a focused regression test rather than a reusable library module.

## Important APIs/Data Structures
functions `print`, `foo`. These items form the observable API/data surface for the UI harness and for any auxiliary crate consumers.

## Control Flow
Execution or checking centers on functions such as `print`, `foo`; many are compile-time fixtures rather than production entry points. There is little dynamic control flow; the important behavior is in parsing, lint collection, type checking, or codegen of the declared items.

## Dependencies
feature gates or feature-like attributes `cfg_select`.

## Integration Points
Inline `//~` annotations bind diagnostics to specific spans in compiletest. It integrates with macro parsing/expansion, hygiene, and span propagation.

## Risks
Diagnostic wording or span changes can require expectation updates even when compiler behavior remains correct. Macro expansion spans and hygiene are part of the test surface, so refactors can move diagnostics.

## Test/Build Signals
inline diagnostics: ERROR=2.

## Source-Derived Notes
- Notable comments: Check that parse errors in arms that are not selected are still reported..
- Macro calls present: `println`, `cfg_select`.
