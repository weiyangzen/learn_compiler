# Research: sources/rust/tests/ui/async-await/future-sizes/future-as-arg.rs

## Purpose
This run-pass UI test exercises future layout and size computation for async lowering in `sources/rust/tests/ui/async-await/future-sizes/future-as-arg.rs`.

## Important APIs/Data Structures
Named items and implementation surfaces: `test`, `use_future`, `main`, `impl std::future::Future<Output = ()>)`.
Attributes and feature gates: No crate or item attributes are central beyond ordinary Rust syntax.

## Control Flow
Observed control-flow and semantic triggers: ``async fn` bodies`, ``.await` suspension points`, `trait implementations`, `macros or macro expansion`.
Inline diagnostics/signals: There are no inline `//~` diagnostics, so success or failure is primarily encoded by directives and compile-test defaults.

## Dependencies
Imports and external crates: No external imports are used beyond the Rust prelude and any compiler-provided test harness context.
Compile-test directives: `edition: 2021`, `run-pass`.

## Integration Points
This file connects to edition-specific parser or lint behavior.

## Risks
Key maintenance risks: async lowering changes can alter captured state, auto traits, or future layout.

## Test/Build Signals
Signals visible from the source: 16 source lines; 2 `async` tokens; 1 `.await` tokens; 0 attribute lines; 0 inline diagnostic markers.
