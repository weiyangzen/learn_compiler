# Research: sources/rust/tests/ui/async-await/issue-72470-llvm-dominate.rs

## Purpose
This build-pass UI test exercises a regression scenario for async/await lowering, diagnostics, or borrow checking in `sources/rust/tests/ui/async-await/issue-72470-llvm-dominate.rs`.

## Important APIs/Data Structures
Named items and implementation surfaces: `main`, `Msg`, `Out`.
Attributes and feature gates: `allow`.

## Control Flow
Observed control-flow and semantic triggers: `async blocks or closures`, ``.await` suspension points`, `manual `Future::poll` or polling helpers`, `macros or macro expansion`, `unsafe operations or unsafe attributes`, `loops and control-flow exits`.
Inline diagnostics/signals: There are no inline `//~` diagnostics, so success or failure is primarily encoded by directives and compile-test defaults.

## Dependencies
Imports and external crates: `std::future::Future`, `std::pin::Pin`, `std::sync::Mutex`, `std::task::Poll::{Pending, Ready}`, `issue_72470_lib`.
Compile-test directives: `compile-flags: -C opt-level=3`, `aux-build: issue-72470-lib.rs`, `edition:2018`, `build-pass`.

## Integration Points
This file connects to cross-crate linkage through `extern crate`, compiletest auxiliary build, edition-specific parser or lint behavior.

## Risks
Key maintenance risks: async lowering changes can alter captured state, auto traits, or future layout; attribute parser and validation changes can affect both acceptance and error recovery; unsafe checking and edition-sensitive unsafe-attribute rules are relevant.

## Test/Build Signals
Signals visible from the source: 66 source lines; 1 `async` tokens; 1 `.await` tokens; 4 attribute lines; 0 inline diagnostic markers.
