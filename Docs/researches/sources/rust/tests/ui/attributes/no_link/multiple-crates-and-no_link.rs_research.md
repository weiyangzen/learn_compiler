# Research: sources/rust/tests/ui/attributes/no_link/multiple-crates-and-no_link.rs

## Purpose
This run-pass UI test exercises attribute parsing, placement, validation, expansion, or diagnostics in `sources/rust/tests/ui/attributes/no_link/multiple-crates-and-no_link.rs`.

## Important APIs/Data Structures
Named items and implementation surfaces: `main`.
Attributes and feature gates: No crate or item attributes are central beyond ordinary Rust syntax.

## Control Flow
Observed control-flow and semantic triggers: `loops and control-flow exits`.
Inline diagnostics/signals: There are no inline `//~` diagnostics, so success or failure is primarily encoded by directives and compile-test defaults.

## Dependencies
Imports and external crates: `empty_crate_2 as t2`, `no_link_crate as t3`.
Compile-test directives: `run-pass`, `needs-crate-type: dylib`, `aux-build:empty-crate-1.rs`, `aux-build:empty-crate-2.rs`, `aux-build:no_link-crate.rs`.

## Integration Points
This file connects to cross-crate linkage through `extern crate`, compiletest auxiliary build.

## Risks
Key maintenance risks: the main risk is losing the narrow regression behavior while refactoring nearby compiler code.

## Test/Build Signals
Signals visible from the source: 17 source lines; 0 `async` tokens; 0 `.await` tokens; 0 attribute lines; 0 inline diagnostic markers.
