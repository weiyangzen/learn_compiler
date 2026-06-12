# Research: sources/rust/tests/ui/autoref-autoderef/auto-ref-bounded-ty-param.rs

## Purpose
This run-pass UI test exercises method lookup through autoref and autoderef adjustments in `sources/rust/tests/ui/autoref-autoderef/auto-ref-bounded-ty-param.rs`.

## Important APIs/Data Structures
Named items and implementation surfaces: `f`, `g`, `main`, `Bar`, `Foo`, `Baz`, `impl Foo for T`, `impl Baz for Bar`.
Attributes and feature gates: No crate or item attributes are central beyond ordinary Rust syntax.

## Control Flow
Observed control-flow and semantic triggers: `trait implementations`, `macros or macro expansion`, `generic/lifetime constraints`, `loops and control-flow exits`.
Inline diagnostics/signals: There are no inline `//~` diagnostics, so success or failure is primarily encoded by directives and compile-test defaults.

## Dependencies
Imports and external crates: No external imports are used beyond the Rust prelude and any compiler-provided test harness context.
Compile-test directives: `run-pass`.

## Integration Points
This file connects to standard rustc UI compile-test pipeline.

## Risks
Key maintenance risks: the main risk is losing the narrow regression behavior while refactoring nearby compiler code.

## Test/Build Signals
Signals visible from the source: 29 source lines; 0 `async` tokens; 0 `.await` tokens; 0 attribute lines; 0 inline diagnostic markers.
