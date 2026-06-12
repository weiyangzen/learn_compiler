# Research: sources/rust/tests/ui/reachable/expr_cast.rs
## Purpose
This file is a reachability and unreachable-code UI test for `expr cast`. It expected to type-check successfully. The leading source comment notes: `Check that we don't warn on `as` casts of never to any as unreachable.`.

## Important APIs/Data Structures
- declares `a`
- declares `b`
- declares `example`
- declares `main`

## Control Flow
- The file drives behavior through main function, macro expansion, lifetime/region constraints.
- Primary callable bodies include: `a`, `b`, `example`, `main`.

## Dependencies
- compiletest directive `//@ edition: 2024`
- attribute `#![deny(unreachable_code)]`

## Integration Points
- Integrated through compiletest directives embedded at the top or inline in this source.

## Risks
- Reachability warnings depend on diverging-expression analysis and lint placement.

## Test/Build Signals
- Directive signal: `//@ check-pass`
- Directive signal: `//@ edition: 2024`
- Source size: 21 lines; non-comment Rust tokens are present in this listed file only.
