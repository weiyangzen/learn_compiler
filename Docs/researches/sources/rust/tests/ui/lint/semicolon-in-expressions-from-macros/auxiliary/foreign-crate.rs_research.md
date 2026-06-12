# Research: sources/rust/tests/ui/lint/semicolon-in-expressions-from-macros/auxiliary/foreign-crate.rs

## Purpose
Validates a focused compiler lint scenario and its diagnostics in the Rust UI test harness. It is an auxiliary crate intended to be compiled or imported by another listed test rather than run alone. The harness expectations are mostly implicit in compile outcome and source-level attributes. The filename topic is `foreign crate`, so the fixture should be read as a focused regression test rather than a reusable library module.

## Important APIs/Data Structures
macros `my_macro`. These items form the observable API/data surface for the UI harness and for any auxiliary crate consumers.

## Control Flow
As an auxiliary source, the primary flow is item definition and export for downstream tests. There is little dynamic control flow; the important behavior is in parsing, lint collection, type checking, or codegen of the declared items.

## Dependencies
only the standard prelude and compiler UI harness conventions visible in this file.

## Integration Points
The file integrates as an auxiliary crate for one or more UI tests via `aux-build` or external-crate use. It integrates with rustc lint registration, lint-level resolution, and diagnostic suggestion machinery.

## Risks
Macro expansion spans and hygiene are part of the test surface, so refactors can move diagnostics. Lint level interactions (`allow`, `warn`, `deny`, `forbid`, `expect`) are often the regression target.

## Test/Build Signals
no inline diagnostic annotations in this source.

## Source-Derived Notes
- Lint/topic tokens seen in source: `semicolon_in_expressions_from_macros`.
- Macro calls present: `macro_rules`.
