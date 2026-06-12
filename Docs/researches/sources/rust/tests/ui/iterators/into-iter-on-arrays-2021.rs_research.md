# Research: sources/rust/tests/ui/iterators/into-iter-on-arrays-2021.rs

## Purpose
This file is a focused Rust compiler UI test in the iterator UI test area. It exercises `into-iter-on-arrays-2021` under check-pass, edition:2021 and records the expected compiler/runtime behavior from this single source file. Local comments identify the scenario as: In 2021, the method dispatches to `IntoIterator for [T; N]`. The `array_into_iter` lint doesn't cover other wrappers that deref to an array..

## Important APIs/Data Structures
- function `main`
- function `deref`
- struct `Array`
- type alias `Target`
- impl `Deref for Array`

## Control Flow
The harness enters `main` where present, then drives the local expressions, assertions, iterator steps, macro expansions, or type-checking scenario. Notable exercised operations include for-loop desugaring. Successful parsing/type-checking or the configured compile mode is the key flow signal.

## Dependencies
- `use std::array::IntoIter`
- `use std::ops::Deref`
- `use std::rc::Rc`
- `edition:2021`

## Integration Points
- Rust UI harness directives: `check-pass`; `edition:2021`.

## Risks
- Edition-specific resolution or method lookup changes can alter the expected behavior.

## Test/Build Signals
- Harness mode/directives: `check-pass`, `edition:2021`.
- Source size: 32 lines, 839 bytes; report generated from this file only.
