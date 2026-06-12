# Research: sources/rust-clippy/tests/ui/redundant_allocation.rs

## Purpose
This file is a focused Rust Clippy UI test for the lint set `boxed_local`, `disallowed_names`. It keeps a compact set of examples in `sources/rust-clippy/tests/ui/redundant_allocation.rs` so the UI harness can verify which constructs should warn, which should be accepted, and where suggestions or diagnostic spans should attach. The source is 155 lines long and is best read as a regression fixture rather than as production code.

## Important APIs/data structures
Important local items detected in the file: `struct MyStruct`, `struct SubT`, `mod outer_box`, `fn box_test6`, `fn box_test7`, `fn box_test8`, `fn box_test9`, `mod outer_rc`, `fn rc_test5`, `fn rc_test7`, `fn rc_test8`, `fn rc_test9`. Explicit implementation blocks detected: no explicit `impl` blocks detected. The test-relevant macro surface includes `unimplemented`. Attributes and lint controls include `#![allow(clippy::boxed_local, clippy::disallowed_names)]`. These APIs and structures are intentionally small so the lint under test can see specific Rust syntax, type shapes, visibility, or trait behavior without unrelated application logic.

## Control flow
The `main` function is the primary entry point and groups the lint-triggering examples for compiletest analysis. Helper functions such as `box_test6`, `box_test7`, `box_test8`, `box_test9`, `rc_test5`, `rc_test7`, `rc_test8`, `rc_test9` and others isolate individual positive and negative cases. Named items `struct MyStruct`, `struct SubT`, `mod outer_box`, `mod outer_rc`, `mod outer_arc`, `mod box_dyn`, `trait T`, `struct S` and others provide the data shapes, trait impls, modules, or constants needed by the lint scenario. Macro invocations including `unimplemented` are part of the tested syntax surface. Runtime side effects are secondary; the important control flow is how the compiler and Clippy walk expressions, patterns, items, and attributes to emit or suppress diagnostics.

## Dependencies
The source imports `use crate::{MyStruct, SubT};`, `use std::boxed::Box;`, `use std::rc::Rc;`, `use std::sync::Arc;`, `use std::path::Path;`. Referenced standard or core types include `Path`, `Rc`, `Arc`, `Box`.

## Integration points
The file integrates with the Clippy UI-test harness through its location under `sources/rust-clippy/tests/ui` and through any in-source compiletest directives or lint attributes. It is a standalone crate or auxiliary crate for the purposes of the test runner; other integration happens through compiler diagnostics, lint levels, macro expansion, type checking, and rustfix applicability rather than through a runtime API. When paired with the broader UI harness, this source path is the stable identifier used to map diagnostics and fixes back to the scenario.

## Risks
- Panicking constructs often appear in macros or assertion forms, so lint span selection must distinguish direct panics from permitted control-flow examples.

## Test/build signals
No `//@` directives are present, so the default Clippy UI-test mode and crate attributes define the expected behavior. The active Clippy lint configuration mentions `clippy::boxed_local`, `clippy::disallowed_names`. No build was run for this research pass; the signal is based on static inspection of the listed source file only.
