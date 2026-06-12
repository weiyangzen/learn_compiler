# Research: sources/rust/tests/ui/async-await/issues/issue-60655-latebound-regions.rs

## Purpose
This check-pass UI test exercises a regression scenario for async/await lowering, diagnostics, or borrow checking in `sources/rust/tests/ui/async-await/issues/issue-60655-latebound-regions.rs`. It enables `type_alias_impl_trait`.

## Important APIs/Data Structures
Named items and implementation surfaces: `null_function_ptr`, `async_nop`, `serve`, `main`, `Func`, `ServeFut`, `here`.
Attributes and feature gates: `feature`, `define_opaque`.

## Control Flow
Observed control-flow and semantic triggers: ``async fn` bodies`, `async blocks or closures`, ``.await` suspension points`, `trait implementations`, `generic/lifetime constraints`, `loops and control-flow exits`.
Inline diagnostics/signals: There are no inline `//~` diagnostics, so success or failure is primarily encoded by directives and compile-test defaults.

## Dependencies
Imports and external crates: `std::future::Future`.
Compile-test directives: `check-pass`, `edition:2018`.

## Integration Points
This file connects to edition-specific parser or lint behavior, nightly feature gating.

## Risks
Key maintenance risks: async lowering changes can alter captured state, auto traits, or future layout; trait solver and opaque type normalization behavior is part of the covered surface; attribute parser and validation changes can affect both acceptance and error recovery.

## Test/Build Signals
Signals visible from the source: 32 source lines; 2 `async` tokens; 1 `.await` tokens; 3 attribute lines; 0 inline diagnostic markers.
