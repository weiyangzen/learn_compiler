# Research: sources/rust/tests/ui/async-await/issue-54239-private-type-triggers-lint.rs

## Purpose
This check-pass UI test exercises a regression scenario for async/await lowering, diagnostics, or borrow checking in `sources/rust/tests/ui/async-await/issue-54239-private-type-triggers-lint.rs`.

## Important APIs/Data Structures
Named items and implementation surfaces: `secret`, `looking`, `main`, `DontLookAtMe`.
Attributes and feature gates: `deny`.

## Control Flow
Observed control-flow and semantic triggers: ``async fn` bodies`, ``.await` suspension points`, `loops and control-flow exits`.
Inline diagnostics/signals: There are no inline `//~` diagnostics, so success or failure is primarily encoded by directives and compile-test defaults.

## Dependencies
Imports and external crates: No external imports are used beyond the Rust prelude and any compiler-provided test harness context.
Compile-test directives: `check-pass`, `edition:2018`.

## Integration Points
This file connects to edition-specific parser or lint behavior.

## Risks
Key maintenance risks: async lowering changes can alter captured state, auto traits, or future layout; attribute parser and validation changes can affect both acceptance and error recovery.

## Test/Build Signals
Signals visible from the source: 17 source lines; 2 `async` tokens; 1 `.await` tokens; 1 attribute lines; 0 inline diagnostic markers.
