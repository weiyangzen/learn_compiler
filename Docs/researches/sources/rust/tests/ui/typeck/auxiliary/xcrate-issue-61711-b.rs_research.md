# Research: sources/rust/tests/ui/typeck/auxiliary/xcrate-issue-61711-b.rs

## Purpose
This Rust UI test covers type checking diagnostics and recovery. It is tied to regression issue(s) #61711.

## Important APIs/Data Structures
- Important declarations include `struct Struct` at line 4.
- Because this is an auxiliary crate, its exported items are intended to be consumed by a paired UI test rather than to emit diagnostics on their own.

## Control Flow
The file is mostly item-level declarations; compilation of those items is the test stimulus.

## Dependencies
imports `crate as alias`; UI-test directives `@ edition:2018`.

## Integration Points
- Integrated as a support crate through `aux-build` or cross-crate test directives from neighboring UI tests.
- Compiletest directives in the source select revisions, editions, flags, pass/fail mode, or environment setup.

## Risks
- Changing exported item names or visibility can break dependent tests even if this file still compiles alone.

## Test/Build Signals
- Directives: `@ edition:2018`.
- Inline diagnostic signal: no inline `//~` diagnostics in this source file.
- The expected outcome is inferred from compiletest defaults or from a companion test that depends on this auxiliary file.
