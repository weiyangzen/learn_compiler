# Research: sources/rust/tests/ui/async-await/track-caller/panic-track-caller.rs

## Purpose
This run-pass UI test exercises core async/await parsing, lowering, type checking, or diagnostics in `sources/rust/tests/ui/async-await/track-caller/panic-track-caller.rs`. It enables `stmt_expr_attributes`.

## Important APIs/Data Structures
Named items and implementation surfaces: `wake`, `block_on`, `bar`, `foo`, `bar_track_caller`, `foo_track_caller`, `bar_assoc`, `foo_assoc`, `when`, `foo_closure`, `foo_block`, `panicked_at`; plus 7 more.
Attributes and feature gates: `feature`, `cfg_attr`, `allow`, `track_caller`, `cfg`.

## Control Flow
Observed control-flow and semantic triggers: ``async fn` bodies`, `async blocks or closures`, ``.await` suspension points`, `manual `Future::poll` or polling helpers`, `trait implementations`, `macros or macro expansion`, `loops and control-flow exits`.
Inline diagnostics/signals: There are no inline `//~` diagnostics, so success or failure is primarily encoded by directives and compile-test defaults.

## Dependencies
Imports and external crates: `std::future::Future`, `std::panic`, `std::sync::{Arc, Mutex}`, `std::task::{Context, Poll, Wake}`, `std::thread::{self, Thread}`.
Compile-test directives: `run-pass`, `edition:2021`, `revisions: afn cls nofeat`, `needs-unwind`.

## Integration Points
This file connects to edition-specific parser or lint behavior, nightly feature gating.

## Risks
Key maintenance risks: async lowering changes can alter captured state, auto traits, or future layout; attribute parser and validation changes can affect both acceptance and error recovery.

## Test/Build Signals
Signals visible from the source: 134 source lines; 16 `async` tokens; 5 `.await` tokens; 14 attribute lines; 0 inline diagnostic markers.
