# Research: sources/rust/tests/ui/print-request/macos-target.rs

## Purpose
This compiler print request UI test exercises compiler output stability. It is a compiletest input whose source-level annotations define the expected compiler behavior for `sources/rust/tests/ui/print-request/macos-target.rs`.

## Important APIs/Data Structures
- Local declarations: `function main`.
- Compiler flags/requests under test include `--print`.

## Control Flow
- Execution or type-checking enters through `main`, with compiletest validating diagnostics around annotated statements.
- The body contains straight-line declarations plus compiletest annotations, which are the main points where the compiler path under test is exercised.

## Dependencies
- Compiletest directives: //@ only-apple; //@ compile-flags: --print deployment-target; //@ normalize-stdout: "\w*_DEPLOYMENT_TARGET" -> "$$OS_DEPLOYMENT_TARGET"; //@ normalize-stdout: "\d+\." -> "$$CURRENT_MAJOR_VERSION."; //@ normalize-stdout: "\d+" -> "$$CURRENT_MINOR_VERSION"; //@ check-pass.

## Integration Points
- Connects to rustc command-line `--print` handling and target/feature validation rather than normal program execution.

## Risks
- Because this is a compiler print request UI test, small compiler changes can regress it by changing diagnostic spans, wording, or whether an annotated case is accepted.
- Output-format changes can be intentional but will require synchronized expected-output updates; otherwise the UI test becomes noisy.

## Test/Build Signals
- Found 6 compiletest directive(s), including `//@ only-apple`.
- No inline `//~` diagnostics were found; pass/fail likely depends on successful compilation, run-pass behavior, or external `.stderr`/`.stdout` expectations.
- The test is expected to type-check successfully without codegen/run requirements.
- Command-line flags in the source are part of the test contract and must be preserved when moving or refactoring it.
- Targeted validation command: `./x.py test sources/rust/tests/ui/print-request/macos-target.rs` (or the corresponding UI-test shard in the Rust test harness).
