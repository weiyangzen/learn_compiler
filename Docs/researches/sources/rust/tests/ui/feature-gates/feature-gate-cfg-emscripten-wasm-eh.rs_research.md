# Research: sources/rust/tests/ui/feature-gates/feature-gate-cfg-emscripten-wasm-eh.rs

## Purpose
This UI test verifies that the `cfg_emscripten_wasm_eh` language feature or attribute remains unavailable without the proper feature gate and emits the expected diagnostics.

## Important APIs and Data Structures
functions: main; attributes: cfg(emscripten_wasm_eh)

## Control Flow
`main` is the harness entry point and sequences the local calls or declarations needed to trigger the assertion; inline diagnostic comments identify the intended failure points

## Dependencies
self-contained UI test crate with no explicit external crate dependency

## Integration Points
compiled by the Rust UI test harness from `sources/rust/tests/ui/feature-gates/feature-gate-cfg-emscripten-wasm-eh.rs`; paired stderr baseline `sources/rust/tests/ui/feature-gates/feature-gate-cfg-emscripten-wasm-eh.stderr`

## Risks
gate-name drift can make the test stale when a feature is stabilized, renamed, removed, or moved behind a different internal gate; diagnostic wording/span changes can require baseline updates even when compiler behavior remains correct; cfg and target filtering must stay aligned with supported platforms

## Test and Build Signals
compile flags: --check-cfg=cfg(emscripten_wasm_eh); expected diagnostics are encoded inline (1 diagnostic marker(s))

Notable harness directives: //@ compile-flags: --check-cfg=cfg(emscripten_wasm_eh)

Representative diagnostic markers: //~^ ERROR `cfg(emscripten_wasm_eh)` is experimental
