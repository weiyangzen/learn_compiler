# Research: sources/rust/tests/coverage/auxiliary/used_inline_crate.rs

## Purpose
- Coverage instrumentation test that exercises source mapping, counters, regions, or reporting behavior.
- Source has 85 lines and lives in `sources/rust/tests/coverage/auxiliary`.
- Detected 1 compiletest directive lines.
- Extracted 10 named declarations or implementation blocks for review.

## Important APIs/Data Structures
- `used_function`: public function declared as `pub fn used_function()`.
- `used_inline_function`: public function declared as `pub fn used_inline_function()`.
- `used_only_from_bin_crate_generic_function`: public function declared as `pub fn used_only_from_bin_crate_generic_function<T: Debug>(arg: T)`.
- `used_only_from_this_lib_crate_generic_function`: public function declared as `pub fn used_only_from_this_lib_crate_generic_function<T: Debug>(arg: T)`.
- `used_from_bin_crate_and_lib_crate_generic_function`: public function declared as `pub fn used_from_bin_crate_and_lib_crate_generic_function<T: Debug>(arg: T)`.
- `used_with_same_type_from_bin_crate_and_lib_crate_generic_function`: public function declared as `pub fn used_with_same_type_from_bin_crate_and_lib_crate_generic_function<T: Debug>(arg: T)`.
- `unused_generic_function`: public function declared as `pub fn unused_generic_function<T: Debug>(arg: T)`.
- `unused_function`: public function declared as `pub fn unused_function()`.
- `unused_private_function`: function declared as `fn unused_private_function()`.
- `use_this_lib_crate`: function declared as `fn use_this_lib_crate()`.

## Control Flow
- The file is primarily a compile/codegen fixture; individual exported or private functions are compiled so test annotations can match their generated artifacts.
- Conditional paths are present and are important for coverage, diagnostics, or codegen shape.
- Looping constructs create repeated control-flow regions or test iterator/desugaring behavior.

## Dependencies
- `//@ compile-flags: -C opt-level=3`
- `use std::fmt::Debug`

## Integration Points
- Compiletest consumes the leading `//@` directives for revisions, flags, target filters, auxiliary builds, and expected failure modes.
- Auxiliary crates, imports, or compile flags connect this file to the test harness without requiring broader project context.
- Coverage tests integrate with rustc coverage instrumentation and llvm-cov report generation.

## Risks
- Coverage output is sensitive to span preservation, macro expansion, optimization level, and llvm-cov formatting.
- Macro expansion may move spans and names away from the visible source locations asserted by the test.

## Test/Build Signals
- Directives: //@ compile-flags: -C opt-level=3.

## Local Notes
- Representative directives: //@ compile-flags: -C opt-level=3.
