# Research: sources/rust/tests/ui/async-await/issues/issue-65419/issue-65419-coroutine-resume-after-completion.rs

## Purpose
This diagnostic UI test exercises a regression scenario for async/await lowering, diagnostics, or borrow checking in `sources/rust/tests/ui/async-await/issues/issue-65419/issue-65419-coroutine-resume-after-completion.rs`. It enables `coroutines, coroutine_trait, stmt_expr_attributes`.

## Important APIs/Data Structures
Named items and implementation surfaces: `main`.
Attributes and feature gates: `feature`.

## Control Flow
Observed control-flow and semantic triggers: ``async fn` bodies`.
Inline diagnostics/signals: There are no inline `//~` diagnostics, so success or failure is primarily encoded by directives and compile-test defaults.

## Dependencies
Imports and external crates: `std::{ops::Coroutine, pin::Pin}`.
Compile-test directives: `run-fail`, `error-pattern:coroutine resumed after completion`, `edition:2018`.

## Integration Points
This file connects to edition-specific parser or lint behavior, nightly feature gating.

## Risks
Key maintenance risks: async lowering changes can alter captured state, auto traits, or future layout; trait solver and opaque type normalization behavior is part of the covered surface; attribute parser and validation changes can affect both acceptance and error recovery.

## Test/Build Signals
Signals visible from the source: 21 source lines; 2 `async` tokens; 0 `.await` tokens; 1 attribute lines; 0 inline diagnostic markers.
