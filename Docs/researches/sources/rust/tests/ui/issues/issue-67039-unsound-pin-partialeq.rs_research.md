# Research: sources/rust/tests/ui/issues/issue-67039-unsound-pin-partialeq.rs

## Purpose
This file is a focused Rust compiler UI regression test for issue 67039, stored in the issue regression area. It exercises `issue-67039-unsound-pin-partialeq` under implicit rustc UI harness behavior and records the expected compiler/runtime behavior from this single source file. Local comments identify the scenario as: Pin's PartialEq implementation allowed to access the pointer allowing for unsoundness by using Rc::get_mut to move value within Rc..

## Important APIs/Data Structures
- function `deref`
- function `eq`
- function `main`
- struct `Apple`
- type alias `Target`
- impl `Deref for Apple`
- impl `PartialEq<Rc<Apple>> for Apple`

## Control Flow
The harness enters `main` where present, then drives the local expressions, assertions, iterator steps, macro expansions, or type-checking scenario. Notable exercised operations include for-loop desugaring. Expected-failure annotations appear on 1 representative error lines, so diagnostic positioning is part of the flow.

## Dependencies
- `use std::ops::Deref`
- `use std::pin::Pin`
- `use std::rc::Rc`

## Integration Points
- Integrated directly through the rustc UI test harness by path and filename; no additional local project integration is visible in the source.

## Risks
- Diagnostic wording, labels, suggestions, or span placement can drift when parser, type-checker, borrow-checker, or trait-solver behavior changes.

## Test/Build Signals
- No explicit pass/fail directive appears in the source; the default UI harness behavior applies.
- Representative expected errors: `//~^ ERROR type mismatch resolving`.
- Source size: 27 lines, 617 bytes; report generated from this file only.
