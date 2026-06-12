# Research: sources/rust/src/tools/clippy/tests/ui/redundant_allocation.rs
## Purpose
- This source is a focused Clippy UI coverage touching `boxed_local, disallowed_names` behavior. It is part of the Clippy UI-test corpus and encodes both lint-triggering examples and non-triggering boundary cases in normal Rust source form.
- Representative expectations: line 16 expects `redundant_allocation` near `pub fn box_test6<T>(foo: Box<Rc<T>>) {}`; line 19 expects `redundant_allocation` near `pub fn box_test7<T>(foo: Box<Arc<T>>) {}`; line 22 expects `redundant_allocation` near `pub fn box_test8() -> Box<Rc<SubT<usize>>> {`; line 28 expects `redundant_allocation` near `pub fn box_test9<T>(foo: Box<Arc<T>>) -> Box<Arc<SubT<T>>> {`.

## Important APIs/Data Structures
- Suppressed helper lints: `boxed_local`, `disallowed_names`.
- Imports and external crates: `use crate::{MyStruct, SubT}`, `use std::boxed::Box`, `use std::rc::Rc`, `use std::sync::Arc`, `use std::path::Path`.
- Defined functions, types, constants, or macros include `box_test6`, `box_test7`, `box_test8`, `box_test9`, `rc_test5`, `rc_test7`, `rc_test8`, `rc_test9`, `arc_test5`, `arc_test6`, `arc_test8`, `arc_test9`.
- Important APIs and operations exercised include `box_test8`, `unimplemented!`, `rc_test5`, `rc_test7`, `rc_test8`, `arc_test5`, `arc_test6`, `arc_test8`, `test_box`, `test_rc`, `test_arc`, `test_rc_box`, `test_box_str`, `test_rc_str`.

## Control Flow
- Top-level flow is organized around ``box_test6`, `box_test7`, `box_test8`, `box_test9`, `rc_test5`, `rc_test7`` plus `main` or compile-only entry points.
- Expected diagnostics are anchored with `//~` markers immediately after or near the expressions under test.

## Dependencies
- Rust dependencies are visible through imports: `use crate::{MyStruct, SubT}`, `use std::boxed::Box`, `use std::rc::Rc`, `use std::sync::Arc`, `use std::path::Path`.

## Integration Points
- Integrated through Clippy compiletest UI discovery by its path under `src/tools/clippy/tests/ui`.
- External surface in this file is limited to `use crate::{MyStruct, SubT}`, `use std::boxed::Box`, `use std::rc::Rc`, `use std::sync::Arc`, `use std::path::Path`.

## Risks
- The main risk is over-normalizing the fixture and removing positive or negative examples that pin a specific Clippy diagnostic boundary.

## Test/Build Signals
- Contains 20 `//~` expectation marker(s) for `redundant_allocation`.
- A meaningful verification run would execute the Clippy UI test for this source and compare generated stderr/fix output against checked expectations.

