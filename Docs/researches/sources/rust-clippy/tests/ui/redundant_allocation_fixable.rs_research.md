# Research: sources/rust-clippy/tests/ui/redundant_allocation_fixable.rs

## Purpose
This file is a focused Rust Clippy UI test for the lint set `boxed_local`, `needless_pass_by_value`, `disallowed_names`. It keeps a compact set of examples in `sources/rust-clippy/tests/ui/redundant_allocation_fixable.rs` so the UI harness can verify which constructs should warn, which should be accepted, and where suggestions or diagnostic spans should attach. The source is 78 lines long and is best read as a regression fixture rather than as production code.

## Important APIs/data structures
Important local items detected in the file: `struct MyStruct`, `struct SubT`, `enum MyEnum`, `mod outer_box`, `fn box_test1`, `fn box_test2`, `fn box_test3`, `fn box_test4_neg`, `fn box_test5`, `mod outer_rc`, `fn rc_test1`, `fn rc_test2`. Explicit implementation blocks detected: no explicit `impl` blocks detected. The test-relevant macro surface includes no macro invocations detected by the static scan. Attributes and lint controls include `#![allow(clippy::boxed_local, clippy::needless_pass_by_value)]`, `#![allow(clippy::disallowed_names)]`. These APIs and structures are intentionally small so the lint under test can see specific Rust syntax, type shapes, visibility, or trait behavior without unrelated application logic.

## Control flow
The `main` function is the primary entry point and groups the lint-triggering examples for compiletest analysis. Helper functions such as `box_test1`, `box_test2`, `box_test3`, `box_test4_neg`, `box_test5`, `rc_test1`, `rc_test2`, `rc_test3` and others isolate individual positive and negative cases. Named items `struct MyStruct`, `struct SubT`, `enum MyEnum`, `mod outer_box`, `mod outer_rc`, `mod outer_arc` provide the data shapes, trait impls, modules, or constants needed by the lint scenario. Runtime side effects are secondary; the important control flow is how the compiler and Clippy walk expressions, patterns, items, and attributes to emit or suppress diagnostics.

## Dependencies
The source imports `use crate::{MyEnum, MyStruct, SubT};`, `use std::boxed::Box;`, `use std::rc::Rc;`, `use std::sync::Arc;`. Referenced standard or core types include `Rc`, `Arc`, `Box`.

## Integration points
The file integrates with the Clippy UI-test harness through its location under `sources/rust-clippy/tests/ui` and through any in-source compiletest directives or lint attributes. It is a standalone crate or auxiliary crate for the purposes of the test runner; other integration happens through compiler diagnostics, lint levels, macro expansion, type checking, and rustfix applicability rather than through a runtime API. When paired with the broader UI harness, this source path is the stable identifier used to map diagnostics and fixes back to the scenario.

## Risks
- Machine-applicable suggestions are part of the contract; small span or applicability changes can break the fixable output.

## Test/build signals
No `//@` directives are present, so the default Clippy UI-test mode and crate attributes define the expected behavior. The active Clippy lint configuration mentions `clippy::boxed_local`, `clippy::needless_pass_by_value`, `clippy::disallowed_names`. No build was run for this research pass; the signal is based on static inspection of the listed source file only.
