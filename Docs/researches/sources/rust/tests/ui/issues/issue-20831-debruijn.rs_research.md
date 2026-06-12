# Research: sources/rust/tests/ui/issues/issue-20831-debruijn.rs

## Purpose
This file is a focused Rust compiler UI regression test for issue 20831, stored in the issue regression area. It exercises `issue-20831-debruijn` under implicit rustc UI harness behavior and records the expected compiler/runtime behavior from this single source file. Local comments identify the scenario as: Regression test for #20831: debruijn index account was thrown off by the (anonymous) lifetime in `<Self as Publisher>::Output`.

## Important APIs/Data Structures
- function `subscribe`
- function `main`
- struct `MyStruct`
- trait `Subscriber`
- trait `Publisher`
- trait `Processor`
- type alias `Input`
- type alias `Output`
- impl `Processor<'a> for P where P : Subscriber + Publisher<'a>`
- impl `Publisher<'a> for MyStruct<'a>`

## Control Flow
The harness enters `main` where present, then drives the local expressions, assertions, iterator steps, macro expansions, or type-checking scenario. Notable exercised operations include for-loop desugaring, boxed allocation or unsizing, trait object behavior. Expected-failure annotations appear on 2 representative error lines, so diagnostic positioning is part of the flow.

## Dependencies
- `use std::cell::RefCell`
- `use std::ops::{Shl, Shr}`

## Integration Points
- Integrated directly through the rustc UI test harness by path and filename; no additional local project integration is visible in the source.

## Risks
- Diagnostic wording, labels, suggestions, or span placement can drift when parser, type-checker, borrow-checker, or trait-solver behavior changes.

## Test/Build Signals
- No explicit pass/fail directive appears in the source; the default UI harness behavior applies.
- Representative expected errors: `//~^^ ERROR cannot infer` | `//~| ERROR may not live long enough`.
- Source size: 41 lines, 1205 bytes; report generated from this file only.
