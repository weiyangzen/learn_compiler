# Research: sources/rust/tests/ui/self/arbitrary_self_types_by_value_reborrow.rs
## Purpose
This listed file exercises arbitrary self type receiver typing, method lookup, and diagnostics for `arbitrary-self-types-by-value-reborrow`. Source comments summarize the scenario as: With arbitrary self types v2, we show an error if there are multiple contenders for a method call in an inner and outer type. The goal is to avoid any possibility of confusion by a new. In compiletest terms, it is expected to compile and run successfully.

## Important APIs/Data Structures
- enum `Callee`
- struct `MyNonNull`
- struct `A`
- impl block
- fn `main`
- Attributes present: `#![feature(arbitrary_self_types)]`, `#![allow(dead_code)]`, `#[derive(Debug, PartialEq)]`.

## Control Flow
- Execution enters `main`, which is the primary runtime or diagnostic trigger for this UI test.

## Dependencies
- No explicit imports or extern crates are visible; dependencies are primarily the language prelude, compiletest harness, and rustc diagnostics.

## Integration Points
- Integration is mainly through the UI test harness: rustc compiles the file and compares emitted diagnostics, output, or exit status with checked expectations.

## Risks
- Arbitrary-self-type tests are sensitive to receiver candidate ordering, deref search, and diagnostic wording.

## Test/Build Signals
- Compiletest directives observed: `run-pass`.
- Inline diagnostic expectation markers: 0.
- Crate/item attributes influencing the build: `#![feature(arbitrary_self_types)]`, `#![allow(dead_code)]`, `#[derive(Debug, PartialEq)]`.
- Source size: 69 line(s), 1656 byte(s), from the listed file only.
