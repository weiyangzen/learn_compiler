# Research: sources/rust/tests/ui/reachable/never-pattern-closure-param-array.rs
## Purpose
This file is a reachability and unreachable-code UI test for `never pattern closure param array`. It expected to type-check successfully; depends on unstable feature gates.

## Important APIs/Data Structures
- declares `main`

## Control Flow
- The file drives behavior through main function, closures.
- Primary callable bodies include: `main`.

## Dependencies
- compiletest directive `//@ edition: 2024`
- attribute `#![feature(never_patterns)]`
- attribute `#![allow(incomplete_features)]`
- attribute `#![allow(unreachable_code)]`

## Integration Points
- Integrated through compiletest directives embedded at the top or inline in this source.

## Risks
- Reachability warnings depend on diverging-expression analysis and lint placement.
- Feature-gated syntax or APIs may change as unstable language/compiler features evolve.

## Test/Build Signals
- Directive signal: `//@ check-pass`
- Directive signal: `//@ edition: 2024`
- Source size: 13 lines; non-comment Rust tokens are present in this listed file only.
