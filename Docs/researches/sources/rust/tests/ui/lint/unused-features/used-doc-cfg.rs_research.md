# Research: sources/rust/tests/ui/lint/unused-features/used-doc-cfg.rs

## Purpose
Targets unused-code lint behavior, including warning placement, span selection, macro interactions, and machine-applicable suggestions. The source is expected to type-check/compile without diagnostics at the checked level. The filename topic is `used doc cfg`, so the fixture should be read as a focused regression test rather than a reusable library module.

## Important APIs/Data Structures
functions `foo`; lint attributes `deny(unused_features)`. These items form the observable API/data surface for the UI harness and for any auxiliary crate consumers.

## Control Flow
Execution or checking centers on functions such as `foo`; many are compile-time fixtures rather than production entry points. Notable flow constructs include `for` loops.

## Dependencies
feature gates or feature-like attributes `doc_cfg`, `feature`; test directives `compile-flags: --check-cfg=cfg(feature,values("enabled_feature"))`.

## Integration Points
UI test directives configure the compile mode and expected harness behavior. It integrates with rustc lint registration, lint-level resolution, and diagnostic suggestion machinery.

## Risks
Changing compile flags, revisions, or auxiliary build directives can silently change which compiler phase is exercised. Lint level interactions (`allow`, `warn`, `deny`, `forbid`, `expect`) are often the regression target.

## Test/Build Signals
directives: check-pass; compile-flags: --check-cfg=cfg(feature,values("enabled_feature")). no inline diagnostic annotations in this source.

## Source-Derived Notes
- Notable comments: Regression test for https://github.com/rust-lang/rust/issues/154487.
- Lint/topic tokens seen in source: `unused`, `unused_features`.
