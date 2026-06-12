# Research: sources/rust-clippy/tests/ui/return_and_then.rs

## Purpose
This file is a focused Rust Clippy UI test for the lint set `return_and_then`, `manual_filter`, `diverging_sub_expression`, `never_loop`. It keeps a compact set of examples in `sources/rust-clippy/tests/ui/return_and_then.rs` so the UI harness can verify which constructs should warn, which should be accepted, and where suggestions or diagnostic spans should attach. The source is 232 lines long and is best read as a regression fixture rather than as production code.

## Important APIs/data structures
Important local items detected in the file: `fn main`, `fn test_opt_block`, `fn test_opt_func`, `fn test_call_chain`, `fn test_res_block`, `fn test_res_func`, `fn test_ref_only`, `fn test_tmp_only`, `fn test_tmp_ref`, `fn test_unconsumed_tmp`, `fn in_closure`, `fn with_return`. Explicit implementation blocks detected: `impl EvenOdd`. The test-relevant macro surface includes `vec`, `format`. Attributes and lint controls include `#![warn(clippy::return_and_then)]`, `#![allow(clippy::manual_filter)]`, `#[expect(clippy::diverging_sub_expression)]`, `#[expect(clippy::never_loop)]`, `#[derive(Debug)]`. These APIs and structures are intentionally small so the lint under test can see specific Rust syntax, type shapes, visibility, or trait behavior without unrelated application logic.

## Control flow
The `main` function is the primary entry point and groups the lint-triggering examples for compiletest analysis. Helper functions such as `test_opt_block`, `test_opt_func`, `test_call_chain`, `test_res_block`, `test_res_func`, `test_ref_only`, `test_tmp_only`, `test_tmp_ref` and others isolate individual positive and negative cases. Named items `mod issue14781`, `mod issue15111`, `struct EvenOdd`, `mod issue14927`, `struct A`, `const MY_A` provide the data shapes, trait impls, modules, or constants needed by the lint scenario. Macro invocations including `vec`, `format` are part of the tested syntax surface. Runtime side effects are secondary; the important control flow is how the compiler and Clippy walk expressions, patterns, items, and attributes to emit or suppress diagnostics.

## Dependencies
The source imports `use std::path::Path;`. Referenced standard or core types include `Path`, `Result`, `Option`, `Vec`, `String`.

## Integration points
The file integrates with the Clippy UI-test harness through its location under `sources/rust-clippy/tests/ui` and through any in-source compiletest directives or lint attributes. It is a standalone crate or auxiliary crate for the purposes of the test runner; other integration happens through compiler diagnostics, lint levels, macro expansion, type checking, and rustfix applicability rather than through a runtime API. When paired with the broader UI harness, this source path is the stable identifier used to map diagnostics and fixes back to the scenario.

## Risks
- Result-returning examples must preserve error types and short-circuit behavior when suggestions introduce `?` or combinators.

## Test/build signals
No `//@` directives are present, so the default Clippy UI-test mode and crate attributes define the expected behavior. The active Clippy lint configuration mentions `clippy::return_and_then`, `clippy::manual_filter`, `clippy::diverging_sub_expression`, `clippy::never_loop`. No build was run for this research pass; the signal is based on static inspection of the listed source file only.
