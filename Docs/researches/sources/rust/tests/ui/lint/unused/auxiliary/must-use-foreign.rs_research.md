# Research: sources/rust/tests/ui/lint/unused/auxiliary/must-use-foreign.rs

## Purpose
Targets unused-code lint behavior, including warning placement, span selection, macro interactions, and machine-applicable suggestions. It is an auxiliary crate intended to be compiled or imported by another listed test rather than run alone. The harness expectations are mostly implicit in compile outcome and source-level attributes. The filename topic is `must use foreign`, so the fixture should be read as a focused regression test rather than a reusable library module.

## Important APIs/Data Structures
functions `new`; structs `Manager`; 2 impl block(s). These items form the observable API/data surface for the UI harness and for any auxiliary crate consumers.

## Control Flow
As an auxiliary source, the primary flow is item definition and export for downstream tests. Notable flow constructs include `async` functions/blocks.

## Dependencies
imports `std::future::Future`.

## Integration Points
UI test directives configure the compile mode and expected harness behavior. The file integrates as an auxiliary crate for one or more UI tests via `aux-build` or external-crate use. It integrates with rustc lint registration, lint-level resolution, and diagnostic suggestion machinery.

## Risks
Lint level interactions (`allow`, `warn`, `deny`, `forbid`, `expect`) are often the regression target.

## Test/Build Signals
directives: edition:2021. no inline diagnostic annotations in this source. edition-sensitive: edition:2021.

## Source-Derived Notes
- Lint/topic tokens seen in source: `unused`.
