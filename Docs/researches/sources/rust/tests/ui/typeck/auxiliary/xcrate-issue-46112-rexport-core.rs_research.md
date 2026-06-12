# Research: sources/rust/tests/ui/typeck/auxiliary/xcrate-issue-46112-rexport-core.rs

## Purpose
This Rust UI test covers type checking diagnostics and recovery. It is tied to regression issue(s) #46112.

## Important APIs/Data Structures
- There are no named API-like declarations; the relevant surface is the expression-level type-checking scenario in the file body.
- Because this is an auxiliary crate, its exported items are intended to be consumed by a paired UI test rather than to emit diagnostics on their own.

## Control Flow
The file is mostly item-level declarations; compilation of those items is the test stimulus.

## Dependencies
only the Rust standard/prelude surface visible in this source file.

## Integration Points
- Integrated as a support crate through `aux-build` or cross-crate test directives from neighboring UI tests.

## Risks
- Changing exported item names or visibility can break dependent tests even if this file still compiles alone.

## Test/Build Signals
- No explicit compiletest directives are present, so default UI-test behavior applies.
- Inline diagnostic signal: no inline `//~` diagnostics in this source file.
- The expected outcome is inferred from compiletest defaults or from a companion test that depends on this auxiliary file.
