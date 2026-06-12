# Research: sources/rust/tests/ui/macros/auxiliary/expr_2021_implicit.rs

## Purpose
Covers macro parsing, expansion, hygiene, builtin macro behavior, or cross-crate macro integration in a UI test. It is an auxiliary crate intended to be compiled or imported by another listed test rather than run alone. The harness expectations are mostly implicit in compile outcome and source-level attributes. The filename topic is `expr 2021 implicit`, so the fixture should be read as a focused regression test rather than a reusable library module.

## Important APIs/Data Structures
macros `m`. These items form the observable API/data surface for the UI harness and for any auxiliary crate consumers.

## Control Flow
As an auxiliary source, the primary flow is item definition and export for downstream tests. There is little dynamic control flow; the important behavior is in parsing, lint collection, type checking, or codegen of the declared items.

## Dependencies
only the standard prelude and compiler UI harness conventions visible in this file.

## Integration Points
UI test directives configure the compile mode and expected harness behavior. The file integrates as an auxiliary crate for one or more UI tests via `aux-build` or external-crate use. It integrates with macro parsing/expansion, hygiene, and span propagation.

## Risks
Macro expansion spans and hygiene are part of the test surface, so refactors can move diagnostics.

## Test/Build Signals
directives: edition:2021. no inline diagnostic annotations in this source. edition-sensitive: edition:2021.

## Source-Derived Notes
- Lint/topic tokens seen in source: `expect`, `an`.
- Macro calls present: `macro_rules`, `compile_error`.
