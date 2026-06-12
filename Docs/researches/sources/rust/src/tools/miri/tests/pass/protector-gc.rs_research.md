# Research: sources/rust/src/tools/miri/tests/pass/protector-gc.rs

## Purpose
General Miri pass-mode regression for Rust language or standard-library behavior. The source is 17 line(s) long and contains 0 assertion site(s), 0 unsafe marker(s), 0 loop keyword occurrence(s), and 0 match expression(s).

## Important APIs/Data Structures
The declared local surface is functions: `oof`, `main`. The notable runtime/API surface is heap allocation. Important call sites or helper names include `allow`, `oof`, `new`, `run_provenance_gc`; these are the names a maintainer would inspect first when the test fails.

## Control Flow
Execution is organized around `main`. successful completion is driven by straight-line evaluation and normal process exit. The structure is intentionally small: the test runner only needs a successful compile and interpreted execution, while the assertions and unsafe blocks encode the semantic contract.

## Dependencies
no explicit `use` imports beyond the prelude. attributes: `path = "../utils/mod.rs"`, `allow(unused)`. runtime/library surface: Miri-specific configuration. These dependencies matter because Miri pass tests are compiled by rustc/compiletest and then interpreted, so feature gates, target filters, and library shims are part of the test contract rather than incidental setup.

## Integration Points
The file belongs to the Miri general pass suite, so its integration point is the compiletest/Miri runner that builds this Rust source and interprets it. The generated research report for this file should therefore be read as coverage for that runner-facing behavior, not as an independent library module.

## Risks
pointer behavior is sensitive to strict-provenance and exposed-address semantics. The practical maintenance risk is false confidence: if assertions are weakened or directives drift, the test may still pass while no longer covering the original Miri behavior.

## Test/Build Signals
the program compiles and exits successfully under Miri. A useful local signal is that this single source remains runnable through the Miri pass-test harness with its header directives preserved; no checklist state is encoded in this report.
