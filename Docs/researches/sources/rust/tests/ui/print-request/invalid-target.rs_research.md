# Research: sources/rust/tests/ui/print-request/invalid-target.rs

## Purpose
This compiler print request UI test exercises compiler output stability. It is a compiletest input whose source-level annotations define the expected compiler behavior for `sources/rust/tests/ui/print-request/invalid-target.rs`.

## Important APIs/Data Structures
- Local declarations: `function main`.
- Compiler flags/requests under test include `--target x86_64-unknown-linux-gnu`, `--print`.

## Control Flow
- Execution or type-checking enters through `main`, with compiletest validating diagnostics around annotated statements.
- The body contains straight-line declarations plus compiletest annotations, which are the main points where the compiler path under test is exercised.
- Inline `//~` annotations attach expected errors, warnings, or notes to the adjacent control-flow or item definitions.

## Dependencies
- Compiletest directives: //@ compile-flags: --target x86_64-unknown-linux-gnu --print deployment-target; //@ needs-llvm-components: x86.

## Integration Points
- Connects to rustc command-line `--print` handling and target/feature validation rather than normal program execution.

## Risks
- Because this is a compiler print request UI test, small compiler changes can regress it by changing diagnostic spans, wording, or whether an annotated case is accepted.
- Output-format changes can be intentional but will require synchronized expected-output updates; otherwise the UI test becomes noisy.

## Test/Build Signals
- Found 2 compiletest directive(s), including `//@ compile-flags: --target x86_64-unknown-linux-gnu --print deployment-target`.
- Found 1 inline expected diagnostic marker(s); these are the strongest pass/fail signals for this file.
- Command-line flags in the source are part of the test contract and must be preserved when moving or refactoring it.
- Targeted validation command: `./x.py test sources/rust/tests/ui/print-request/invalid-target.rs` (or the corresponding UI-test shard in the Rust test harness).
