# Research: sources/rust/tests/ui/async-await/missed-capture-issue-107414.rs

## Purpose
This check-pass UI test exercises a regression scenario for async/await lowering, diagnostics, or borrow checking in `sources/rust/tests/ui/async-await/missed-capture-issue-107414.rs`.

## Important APIs/Data Structures
Named items and implementation surfaces: `main`, `fn_taking_struct_b`, `get_struct_a_async`, `ice`, `if_let`, `StructA`, `StructB`, `impl StructA`.
Attributes and feature gates: No crate or item attributes are central beyond ordinary Rust syntax.

## Control Flow
Observed control-flow and semantic triggers: ``async fn` bodies`, ``.await` suspension points`, `trait implementations`.
Inline diagnostics/signals: There are no inline `//~` diagnostics, so success or failure is primarily encoded by directives and compile-test defaults.

## Dependencies
Imports and external crates: No external imports are used beyond the Rust prelude and any compiler-provided test harness context.
Compile-test directives: `check-pass`, `edition:2018`.

## Integration Points
This file connects to edition-specific parser or lint behavior.

## Risks
Key maintenance risks: async lowering changes can alter captured state, auto traits, or future layout.

## Test/Build Signals
Signals visible from the source: 31 source lines; 3 `async` tokens; 2 `.await` tokens; 0 attribute lines; 0 inline diagnostic markers.
