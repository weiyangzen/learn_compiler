# Research: sources/rust/tests/ui/attributes/used_with_archive.rs

## Purpose
This run-pass UI test exercises attribute parsing, placement, validation, expansion, or diagnostics in `sources/rust/tests/ui/attributes/used_with_archive.rs`.

## Important APIs/Data Structures
Named items and implementation surfaces: `main`.
Attributes and feature gates: No crate or item attributes are central beyond ordinary Rust syntax.

## Control Flow
Observed control-flow and semantic triggers: `macros or macro expansion`, `loops and control-flow exits`.
Inline diagnostics/signals: There are no inline `//~` diagnostics, so success or failure is primarily encoded by directives and compile-test defaults.

## Dependencies
Imports and external crates: `used_pre_main_constructor as _`.
Compile-test directives: `run-pass`, `check-run-results`, `aux-build: used_pre_main_constructor.rs`, `ignore-wasm ctor doesn't work on WASM`.

## Integration Points
This file connects to cross-crate linkage through `extern crate`, compiletest auxiliary build.

## Risks
Key maintenance risks: the main risk is losing the narrow regression behavior while refactoring nearby compiler code.

## Test/Build Signals
Signals visible from the source: 16 source lines; 0 `async` tokens; 0 `.await` tokens; 0 attribute lines; 0 inline diagnostic markers.
