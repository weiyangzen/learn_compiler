# Research: sources/rust/tests/ui/print-request/print-calling-conventions.rs

## Purpose
This compiler print request UI test exercises compiler output stability. It is a compiletest input whose source-level annotations define the expected compiler behavior for `sources/rust/tests/ui/print-request/print-calling-conventions.rs`.

## Important APIs/Data Structures
- Compiler flags/requests under test include `--print`.

## Control Flow
- The file is primarily declarative; compiletest drives rustc over the crate and checks item visibility, layout output, or diagnostics without a complex runtime path.
- The body contains straight-line declarations plus compiletest annotations, which are the main points where the compiler path under test is exercised.

## Dependencies
- Compiletest directives: //@ compile-flags: --print calling-conventions; //@ build-pass.

## Integration Points
- Connects to rustc command-line `--print` handling and target/feature validation rather than normal program execution.

## Risks
- Because this is a compiler print request UI test, small compiler changes can regress it by changing diagnostic spans, wording, or whether an annotated case is accepted.
- Output-format changes can be intentional but will require synchronized expected-output updates; otherwise the UI test becomes noisy.

## Test/Build Signals
- Found 2 compiletest directive(s), including `//@ compile-flags: --print calling-conventions`.
- No inline `//~` diagnostics were found; pass/fail likely depends on successful compilation, run-pass behavior, or external `.stderr`/`.stdout` expectations.
- Command-line flags in the source are part of the test contract and must be preserved when moving or refactoring it.
- Targeted validation command: `./x.py test sources/rust/tests/ui/print-request/print-calling-conventions.rs` (or the corresponding UI-test shard in the Rust test harness).
