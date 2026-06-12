# Research: sources/rust/tests/ui/lint/unused-features/used-language-features.rs

## Purpose
Targets unused-code lint behavior, including warning placement, span selection, macro interactions, and machine-applicable suggestions. The source is expected to type-check/compile without diagnostics at the checked level. The filename topic is `used language features`, so the fixture should be read as a focused regression test rather than a reusable library module.

## Important APIs/Data Structures
functions `use_decl_macro`, `use_rustc_attrs`; lint attributes `deny(unused_features)`. These items form the observable API/data surface for the UI harness and for any auxiliary crate consumers.

## Control Flow
Execution or checking centers on functions such as `use_decl_macro`, `use_rustc_attrs`; many are compile-time fixtures rather than production entry points. There is little dynamic control flow; the important behavior is in parsing, lint collection, type checking, or codegen of the declared items.

## Dependencies
feature gates or feature-like attributes `decl_macro`, `feature`, `rustc_attrs`.

## Integration Points
UI test directives configure the compile mode and expected harness behavior. It integrates with rustc lint registration, lint-level resolution, and diagnostic suggestion machinery.

## Risks
Macro expansion spans and hygiene are part of the test surface, so refactors can move diagnostics. Lint level interactions (`allow`, `warn`, `deny`, `forbid`, `expect`) are often the regression target.

## Test/Build Signals
directives: check-pass. no inline diagnostic annotations in this source.

## Source-Derived Notes
- Notable comments: Used language features.
- Lint/topic tokens seen in source: `unused`, `unused_features`.
- Macro calls present: `m`.
