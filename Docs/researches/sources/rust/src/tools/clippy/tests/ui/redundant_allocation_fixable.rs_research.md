# Research: sources/rust/src/tools/clippy/tests/ui/redundant_allocation_fixable.rs
## Purpose
- This source is a focused Clippy UI coverage touching `boxed_local, needless_pass_by_value, disallowed_names` behavior. It is part of the Clippy UI-test corpus and encodes both lint-triggering examples and non-triggering boundary cases in normal Rust source form.
- Representative expectations: line 22 expects `redundant_allocation` near `pub fn box_test1<T>(foo: Box<&T>) {}`; line 25 expects `redundant_allocation` near `pub fn box_test2(foo: Box<&MyStruct>) {}`; line 28 expects `redundant_allocation` near `pub fn box_test3(foo: Box<&MyEnum>) {}`; line 33 expects `redundant_allocation` near `pub fn box_test5<T>(foo: Box<Box<T>>) {}`.

## Important APIs/Data Structures
- Suppressed helper lints: `boxed_local`, `needless_pass_by_value`, `disallowed_names`.
- Imports and external crates: `use crate::{MyEnum, MyStruct, SubT}`, `use std::boxed::Box`, `use std::rc::Rc`, `use std::sync::Arc`.
- Defined functions, types, constants, or macros include `box_test1`, `box_test2`, `box_test3`, `box_test4_neg`, `box_test5`, `rc_test1`, `rc_test2`, `rc_test3`, `rc_test4_neg`, `rc_test6`, `arc_test1`, `arc_test2`.
- Important APIs and operations exercised include `box_test2`, `box_test3`, `box_test4_neg`, `rc_test2`, `rc_test3`, `rc_test4_neg`, `rc_test6`, `arc_test2`, `arc_test3`, `arc_test4_neg`, `arc_test7`, `main`.

## Control Flow
- Top-level flow is organized around ``box_test1`, `box_test2`, `box_test3`, `box_test4_neg`, `box_test5`, `rc_test1`` plus `main` or compile-only entry points.
- Expected diagnostics are anchored with `//~` markers immediately after or near the expressions under test.

## Dependencies
- Rust dependencies are visible through imports: `use crate::{MyEnum, MyStruct, SubT}`, `use std::boxed::Box`, `use std::rc::Rc`, `use std::sync::Arc`.

## Integration Points
- Integrated through Clippy compiletest UI discovery by its path under `src/tools/clippy/tests/ui`.
- External surface in this file is limited to `use crate::{MyEnum, MyStruct, SubT}`, `use std::boxed::Box`, `use std::rc::Rc`, `use std::sync::Arc`.

## Risks
- The main risk is over-normalizing the fixture and removing positive or negative examples that pin a specific Clippy diagnostic boundary.

## Test/Build Signals
- Contains 12 `//~` expectation marker(s) for `redundant_allocation`.
- A meaningful verification run would execute the Clippy UI test for this source and compare generated stderr/fix output against checked expectations.

