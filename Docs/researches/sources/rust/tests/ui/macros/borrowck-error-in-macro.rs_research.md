# Research: sources/rust/tests/ui/macros/borrowck-error-in-macro.rs

## Purpose
Covers macro parsing, expansion, hygiene, builtin macro behavior, or cross-crate macro integration in a UI test. Inline expectation comments mark the diagnostics that make the test meaningful. The filename topic is `borrowck error in macro`, so the fixture should be read as a focused regression test rather than a reusable library module.

## Important APIs/Data Structures
minimal top-level items; attributes and expressions are the key test surface. These items form the observable API/data surface for the UI harness and for any auxiliary crate consumers.

## Control Flow
The file is mostly declarative; compiler phases consume the items and attributes directly. There is little dynamic control flow; the important behavior is in parsing, lint collection, type checking, or codegen of the declared items.

## Dependencies
extern crates `borrowck_error_in_macro`; test directives `aux-build: borrowck-error-in-macro.rs`.

## Integration Points
UI test directives configure the compile mode and expected harness behavior. Inline `//~` annotations bind diagnostics to specific spans in compiletest. External crate declarations create cross-crate boundaries for lint, macro, or LTO behavior. It integrates with macro parsing/expansion, hygiene, and span propagation.

## Risks
Diagnostic wording or span changes can require expectation updates even when compiler behavior remains correct. Changing compile flags, revisions, or auxiliary build directives can silently change which compiler phase is exercised. Macro expansion spans and hygiene are part of the test surface, so refactors can move diagnostics.

## Test/Build Signals
directives: edition:2015..2021; aux-build: borrowck-error-in-macro.rs; error-pattern: a call in this macro requires a mutable binding due to mutable borrow of `d`. inline diagnostics: ERROR=1. edition-sensitive: edition:2015..2021.

## Source-Derived Notes
- Notable comments: FIXME: remove error-pattern (see #141896).
- Macro calls present: `ice`.
