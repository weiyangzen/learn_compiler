# Research: sources/rust/tests/ui/print-request/stability.rs

## Purpose
This compiler print request UI test exercises compiler output stability. It is a compiletest input whose source-level annotations define the expected compiler behavior for `sources/rust/tests/ui/print-request/stability.rs`.

## Important APIs/Data Structures
- Local declarations: `function main`.
- Compiler flags/requests under test include `--print`.

## Control Flow
- Execution or type-checking enters through `main`, with compiletest validating diagnostics around annotated statements.
- The body contains straight-line declarations plus compiletest annotations, which are the main points where the compiler path under test is exercised.

## Dependencies
- Compiletest directives: //@ dont-check-compiler-stdout; //@ dont-check-compiler-stderr; //@ revisions: all_target_specs_json; //@[all_target_specs_json] compile-flags: --print=all-target-specs-json; //@ revisions: crate_root_lint_levels; //@[crate_root_lint_levels] compile-flags: --print=crate-root-lint-levels; //@ revisions: check_cfg; //@[check_cfg] compile-flags: --print=check-cfg; plus 56 more.

## Integration Points
- Connects to rustc command-line `--print` handling and target/feature validation rather than normal program execution.
- Revision directives mean the same source is compiled under multiple configurations, so report expectations may be revision-specific.

## Risks
- Because this is a compiler print request UI test, small compiler changes can regress it by changing diagnostic spans, wording, or whether an annotated case is accepted.
- Output-format changes can be intentional but will require synchronized expected-output updates; otherwise the UI test becomes noisy.

## Test/Build Signals
- Found 64 compiletest directive(s), including `//@ dont-check-compiler-stdout`.
- Found 5 inline expected diagnostic marker(s); these are the strongest pass/fail signals for this file.
- The test is expected to type-check successfully without codegen/run requirements.
- Command-line flags in the source are part of the test contract and must be preserved when moving or refactoring it.
- Targeted validation command: `./x.py test sources/rust/tests/ui/print-request/stability.rs` (or the corresponding UI-test shard in the Rust test harness).
