# Research: sources/rust/tests/ui/async-await/issues/issue-66695-static-refs.rs

## Purpose
This build-pass UI test exercises a regression scenario for async/await lowering, diagnostics, or borrow checking in `sources/rust/tests/ui/async-await/issues/issue-66695-static-refs.rs`.

## Important APIs/Data Structures
Named items and implementation surfaces: `fun`, `main`, `A`.
Attributes and feature gates: No crate or item attributes are central beyond ordinary Rust syntax.

## Control Flow
Observed control-flow and semantic triggers: ``async fn` bodies`, `async blocks or closures`, ``.await` suspension points`, `compile-time constants or const generics`.
Inline diagnostics/signals: There are no inline `//~` diagnostics, so success or failure is primarily encoded by directives and compile-test defaults.

## Dependencies
Imports and external crates: No external imports are used beyond the Rust prelude and any compiler-provided test harness context.
Compile-test directives: `build-pass`, `edition:2018`.

## Integration Points
This file connects to edition-specific parser or lint behavior.

## Risks
Key maintenance risks: async lowering changes can alter captured state, auto traits, or future layout.

## Test/Build Signals
Signals visible from the source: 26 source lines; 9 `async` tokens; 6 `.await` tokens; 0 attribute lines; 0 inline diagnostic markers.
