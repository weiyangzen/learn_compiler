# Research: sources/rust/tests/ui/reachable/issue-948.rs
## Purpose
This file is a reachability and unreachable-code UI test for `issue 948`. It records compiler behavior for this focused source fixture.

## Important APIs/Data Structures
- declares `Point`
- declares `main`

## Control Flow
- The file drives behavior through main function, macro expansion.
- Primary callable bodies include: `main`.
- The control path deliberately reaches an error, panic, or explicit exit condition to test emitted status/diagnostics.

## Dependencies
- compiletest directive `//@ needs-subprocess`
- attribute `#![allow(unused_variables)]`

## Integration Points
- Integrated through compiletest directives embedded at the top or inline in this source.

## Risks
- Reachability warnings depend on diverging-expression analysis and lint placement.

## Test/Build Signals
- Directive signal: `//@ run-fail`
- Directive signal: `//@ error-pattern:beep boop`
- Directive signal: `//@ needs-subprocess`
- Source size: 15 lines; non-comment Rust tokens are present in this listed file only.
