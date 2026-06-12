# Research: sources/rust/tests/ui/reachable/boolean-negation-in-unreachable-code-7344.rs
## Purpose
This file is a reachability and unreachable-code UI test for `boolean negation in unreachable code 7344`. It expected to compile and run. The leading source comment notes: `https://github.com/rust-lang/rust/issues/7344`.

## Important APIs/Data Structures
- declares `foo`
- declares `bar`
- declares `baz`
- declares `main`

## Control Flow
- The file drives behavior through main function.
- Primary callable bodies include: `foo`, `bar`, `baz`, `main`.

## Dependencies
- attribute `#![allow(unused_must_use)]`
- attribute `#![allow(unreachable_code)]`

## Integration Points
- Integrated through compiletest directives embedded at the top or inline in this source.

## Risks
- Reachability warnings depend on diverging-expression analysis and lint placement.

## Test/Build Signals
- Directive signal: `//@ run-pass`
- Source size: 22 lines; non-comment Rust tokens are present in this listed file only.
