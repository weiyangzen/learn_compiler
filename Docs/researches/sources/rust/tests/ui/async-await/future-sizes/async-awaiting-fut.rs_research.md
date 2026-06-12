# Research: sources/rust/tests/ui/async-await/future-sizes/async-awaiting-fut.rs

## Purpose
This build-pass UI test exercises future layout and size computation for async lowering in `sources/rust/tests/ui/async-await/future-sizes/async-awaiting-fut.rs`.

## Important APIs/Data Structures
Named items and implementation surfaces: `wait`, `big_fut`, `calls_fut`, `test`, `lib`, `impl std::future::Future<Output = ()>)`.
Attributes and feature gates: No crate or item attributes are central beyond ordinary Rust syntax.

## Control Flow
Observed control-flow and semantic triggers: ``async fn` bodies`, ``.await` suspension points`, `trait implementations`, `loops and control-flow exits`.
Inline diagnostics/signals: There are no inline `//~` diagnostics, so success or failure is primarily encoded by directives and compile-test defaults.

## Dependencies
Imports and external crates: No external imports are used beyond the Rust prelude and any compiler-provided test harness context.
Compile-test directives: `compile-flags: -C debuginfo=0`, `compile-flags: -C panic=abort -Z print-type-sizes --crate-type lib`, `needs-deterministic-layouts`, `edition:2021`, `build-pass`, `no-pass-override (codegen affects -Zprint-type-sizes)`, `only-x86_64`.

## Integration Points
This file connects to edition-specific parser or lint behavior.

## Risks
Key maintenance risks: async lowering changes can alter captured state, auto traits, or future layout.

## Test/Build Signals
Signals visible from the source: 28 source lines; 4 `async` tokens; 4 `.await` tokens; 0 attribute lines; 0 inline diagnostic markers.
