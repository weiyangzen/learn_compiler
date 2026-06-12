# Research: sources/rust/tests/ui/reachable/expr_andand.rs
## Purpose
This file is a reachability and unreachable-code UI test for `expr andand`. It expected to type-check successfully. The leading source comment notes: `No error here.`.

## Important APIs/Data Structures
- declares `foo`
- declares `main`

## Control Flow
- The file drives behavior through main function, macro expansion.
- Primary callable bodies include: `foo`, `main`.

## Dependencies
- attribute `#![allow(unused_variables)]`
- attribute `#![allow(dead_code)]`
- attribute `#![deny(unreachable_code)]`

## Integration Points
- Integrated through compiletest directives embedded at the top or inline in this source.

## Risks
- Reachability warnings depend on diverging-expression analysis and lint placement.

## Test/Build Signals
- Directive signal: `//@ check-pass`
- Source size: 13 lines; non-comment Rust tokens are present in this listed file only.
