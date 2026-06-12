# Research: sources/rust/tests/ui/typeck/auxiliary/derive-demo-issue-136343.rs

## Purpose
This Rust UI test covers type checking diagnostics and recovery. It is tied to regression issue(s) #136343.

## Important APIs/Data Structures
- Important declarations include `fn sample` at line 5.
- Because this is an auxiliary crate, its exported items are intended to be consumed by a paired UI test rather than to emit diagnostics on their own.

## Control Flow
The file is organized around helper functions whose signatures or bodies instantiate the type-system case under test.

## Dependencies
imports `proc_macro::TokenStream`; extern crates `proc_macro`.

## Integration Points
- Integrated as a support crate through `aux-build` or cross-crate test directives from neighboring UI tests.

## Risks
- Changing exported item names or visibility can break dependent tests even if this file still compiles alone.

## Test/Build Signals
- No explicit compiletest directives are present, so default UI-test behavior applies.
- Inline diagnostic signal: no inline `//~` diagnostics in this source file.
- The expected outcome is inferred from compiletest defaults or from a companion test that depends on this auxiliary file.
