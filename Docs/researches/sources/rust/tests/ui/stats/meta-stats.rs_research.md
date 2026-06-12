# Research: sources/rust/tests/ui/stats/meta-stats.rs

## Purpose

`sources/rust/tests/ui/stats/meta-stats.rs` is a Rust UI-test source file for compiler statistics reporting. It acts as a build-pass compilation test, directives: build-pass, dont-check-compiler-stderr, compile-flags: -Zmeta-stats, key declarations include fn a and keeps the compiler behavior around `meta-stats.rs` pinned to this small fixture rather than to a larger crate.

## Important APIs and Data Structures

- Fn declarations: `a`

## Control Flow

The declared functions `a` provide the primary control-flow surface.

## Dependencies

- Crate attributes: `#![crate_type = "lib"]`

## Integration Points

- Located under `tests/ui/stats`, so it is consumed by rustc compiletest as part of the UI suite for compiler statistics reporting.

## Risks

- The main risk is reducing the fixture so far that it no longer exercises the specific compiler path implied by its filename and assertions.

## Test and Build Signals

- Compiletest directives: build-pass, dont-check-compiler-stderr, compile-flags: -Zmeta-stats
- Expected mode: build-pass compilation test.
- Custom compile flags are part of the test surface and should be preserved when moving or minimizing the file.
