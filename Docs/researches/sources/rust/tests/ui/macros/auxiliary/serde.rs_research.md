# Research: sources/rust/tests/ui/macros/auxiliary/serde.rs

## Purpose
Covers macro parsing, expansion, hygiene, builtin macro behavior, or cross-crate macro integration in a UI test. It is an auxiliary crate intended to be compiled or imported by another listed test rather than run alone. The harness expectations are mostly implicit in compile outcome and source-level attributes. The filename topic is `serde`, so the fixture should be read as a focused regression test rather than a reusable library module.

## Important APIs/Data Structures
functions `serialize`, `deserialize`. These items form the observable API/data surface for the UI harness and for any auxiliary crate consumers.

## Control Flow
As an auxiliary source, the primary flow is item definition and export for downstream tests. There is little dynamic control flow; the important behavior is in parsing, lint collection, type checking, or codegen of the declared items.

## Dependencies
extern crates `proc_macro`; imports `proc_macro::*`; feature gates or feature-like attributes `proc_macro_quote`, `feature`, `proc_macro`.

## Integration Points
UI test directives configure the compile mode and expected harness behavior. The file integrates as an auxiliary crate for one or more UI tests via `aux-build` or external-crate use. External crate declarations create cross-crate boundaries for lint, macro, or LTO behavior. It integrates with macro parsing/expansion, hygiene, and span propagation.

## Risks
Macro expansion spans and hygiene are part of the test surface, so refactors can move diagnostics.

## Test/Build Signals
directives: force-host; no-prefer-dynamic. no inline diagnostic annotations in this source.

## Source-Derived Notes
- Macro calls present: `quote`.
