# Research: sources/rust/tests/ui/typeck/auxiliary/tdticc_coherence_lib.rs

## Purpose
This Rust UI test covers type checking diagnostics and recovery.

## Important APIs/Data Structures
- Important declarations include `struct Something` at line 6.
- Enabled unstable features include `auto_traits`, `core`, which are part of the tested compiler surface.
- Because this is an auxiliary crate, its exported items are intended to be consumed by a paired UI test rather than to emit diagnostics on their own.

## Control Flow
The file is mostly item-level declarations; compilation of those items is the test stimulus.

## Dependencies
feature gates `auto_traits`, `core`.

## Integration Points
- Integrated as a support crate through `aux-build` or cross-crate test directives from neighboring UI tests.

## Risks
- Changing exported item names or visibility can break dependent tests even if this file still compiles alone.

## Test/Build Signals
- No explicit compiletest directives are present, so default UI-test behavior applies.
- Inline diagnostic signal: no inline `//~` diagnostics in this source file.
- The expected outcome is inferred from compiletest defaults or from a companion test that depends on this auxiliary file.
