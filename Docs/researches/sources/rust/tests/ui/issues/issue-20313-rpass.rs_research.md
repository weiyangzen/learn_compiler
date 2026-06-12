# Research: sources/rust/tests/ui/issues/issue-20313-rpass.rs

## Purpose
This file is a focused Rust compiler UI regression test for issue 20313, stored in the issue regression area. It exercises `issue-20313-rpass` under run-pass and records the expected compiler/runtime behavior from this single source file.

## Important APIs/Data Structures
- function `sqrt`
- function `main`
- Feature gates: `link_llvm_intrinsics`.
- Crate-level attributes/directives in code: `#![allow(dead_code)]`, `#![feature(link_llvm_intrinsics)]`.

## Control Flow
The harness enters `main` where present, then drives the local expressions, assertions, iterator steps, macro expansions, or type-checking scenario. Successful compilation and execution, rather than emitted diagnostics, is the key flow signal.

## Dependencies
- No external crate or module dependency is declared in this file; dependencies are the Rust standard/core/prelude facilities implied by the tested constructs.

## Integration Points
- Rust UI harness directives: `run-pass`.

## Risks
- Feature-gated syntax or unstable library APIs can require updates when gates are renamed, stabilized, or removed.

## Test/Build Signals
- Harness mode/directives: `run-pass`.
- Source size: 10 lines, 161 bytes; report generated from this file only.
