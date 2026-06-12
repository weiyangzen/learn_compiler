# Research: sources/rust/tests/ui/macros/auxiliary/unstable-macros.rs

## Purpose
Covers macro parsing, expansion, hygiene, builtin macro behavior, or cross-crate macro integration in a UI test. It is an auxiliary crate intended to be compiled or imported by another listed test rather than run alone. The harness expectations are mostly implicit in compile outcome and source-level attributes. The filename topic is `unstable macros`, so the fixture should be read as a focused regression test rather than a reusable library module.

## Important APIs/Data Structures
macros `unstable_macro`, `deprecated_macro`. These items form the observable API/data surface for the UI harness and for any auxiliary crate consumers.

## Control Flow
As an auxiliary source, the primary flow is item definition and export for downstream tests. There is little dynamic control flow; the important behavior is in parsing, lint collection, type checking, or codegen of the declared items.

## Dependencies
feature gates or feature-like attributes `decl_macro`, `staged_api`, `feature`.

## Integration Points
The file integrates as an auxiliary crate for one or more UI tests via `aux-build` or external-crate use. It integrates with macro parsing/expansion, hygiene, and span propagation.

## Risks
Macro expansion spans and hygiene are part of the test surface, so refactors can move diagnostics.

## Test/Build Signals
no inline diagnostic annotations in this source.

## Source-Derived Notes
- Notable comments: FIXME: Cannot use a `pub` macro 2.0 in a staged API crate due to reachability issues. | #[unstable(feature = "unstable_macros", issue = "none")] | pub macro unstable_macro_modern() {}.
- Macro calls present: `macro_rules`.
