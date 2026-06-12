# Research: sources/rust/tests/ui/issues/issue-3574.rs

## Purpose
This file is a focused Rust compiler UI regression test for issue 3574, stored in the issue regression area. It exercises `issue-3574` under run-pass and records the expected compiler/runtime behavior from this single source file. Local comments identify the scenario as: rustc --test match_borrowed_str.rs.rs && ./match_borrowed_str.rs.

## Important APIs/Data Structures
- function `compare`
- function `main`

## Control Flow
The harness enters `main` where present, then drives the local expressions, assertions, iterator steps, macro expansions, or type-checking scenario. Notable exercised operations include runtime assertions. Successful compilation and execution, rather than emitted diagnostics, is the key flow signal.

## Dependencies
- No external crate or module dependency is declared in this file; dependencies are the Rust standard/core/prelude facilities implied by the tested constructs.

## Integration Points
- Rust UI harness directives: `run-pass`.

## Risks
- The main risk is accidental broadening or weakening of the regression so it no longer covers the original compiler behavior.

## Test/Build Signals
- Harness mode/directives: `run-pass`.
- Source size: 14 lines, 253 bytes; report generated from this file only.
