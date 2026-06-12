# Research: sources/rust/tests/ui/typeck/issue-61711-once-caused-rustc-inf-loop.rs

## Purpose
This Rust UI test covers type checking diagnostics and recovery. It is tied to regression issue(s) #61711. Top-level comments frame the case as: `Issue 61711: A crate pub re-exporting crate was causing an`; `infinite loop.`.

## Important APIs/Data Structures
- Important declarations include `fn f` at line 10; `fn main` at line 11.

## Control Flow
The test is driven from `main`, which constructs the key expressions that force type checking, inference, or diagnostic emission.

## Dependencies
UI-test directives `@ edition:2018`, `@ aux-build:xcrate-issue-61711-b.rs`, `@ compile-flags:--extern xcrate_issue_61711_b`, `@ build-pass`.

## Integration Points
- Builds one or more auxiliary crates before compiling this test, so cross-crate visibility and metadata are part of the scenario.
- Compiletest directives in the source select revisions, editions, flags, pass/fail mode, or environment setup.

## Risks
- The main risk is accidentally broadening or narrowing the type-checking scenario so it no longer exercises the intended compiler path.

## Test/Build Signals
- Directives: `@ edition:2018`; `@ aux-build:xcrate-issue-61711-b.rs`; `@ compile-flags:--extern xcrate_issue_61711_b`; `@ build-pass`.
- Inline diagnostic signal: no inline `//~` diagnostics in this source file.
- The expected outcome is inferred from compiletest defaults or from a companion test that depends on this auxiliary file.
