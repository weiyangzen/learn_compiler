# Research: sources/rust/tests/ui/typeck/invalid-sugg-for-derive-macro-issue-136343.rs

## Purpose
This Rust UI test covers type checking diagnostics and recovery. It is tied to regression issue(s) #136343.

## Important APIs/Data Structures
- Important declarations include `struct Test` at line 8; `fn main` at line 10.

## Control Flow
The test is driven from `main`, which constructs the key expressions that force type checking, inference, or diagnostic emission. Inline diagnostic annotations mark the exact statements or items expected to fail, keeping the control-flow focus on compiler behavior rather than runtime execution.

## Dependencies
extern crates `derive_demo_issue_136343`; UI-test directives `@ proc-macro: derive-demo-issue-136343.rs`, `@ ignore-backends: gcc`.

## Integration Points
- Integrated directly into Rust compiletest as a standalone UI test file.
- Compiletest directives in the source select revisions, editions, flags, pass/fail mode, or environment setup.
- Inline annotations connect source spans to expected diagnostics, so `.stderr` output and compiler wording are likely coupled to this file.

## Risks
- Expected-error annotations make this test fragile to diagnostic span, label, and suggestion changes.

## Test/Build Signals
- Directives: `@ proc-macro: derive-demo-issue-136343.rs`; `@ ignore-backends: gcc`.
- Inline diagnostic signal: error=1.
- Representative annotations: error at line 7 (`mismatched types`).
- The expected outcome is compile failure with diagnostics matching the annotations and generated stderr.
