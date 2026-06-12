# Research: sources/rust/tests/ui/reachable/unreachable-try-pattern.rs
## Purpose
This file is a reachability and unreachable-code UI test for `unreachable try pattern`. It expected to type-check successfully; depends on unstable feature gates.

## Important APIs/Data Structures
- declares `Void`
- declares `from`
- declares `bar`
- declares `foo`
- declares `qux`
- declares `vom`
- declares `main`

## Control Flow
- The file drives behavior through main function, match expressions, loops/iteration.
- Primary callable bodies include: `from`, `bar`, `foo`, `qux`, `vom`, `main`.

## Dependencies
- attribute `#![feature(never_type, exhaustive_patterns)]`
- attribute `#![warn(unreachable_code)]`
- attribute `#![warn(unreachable_patterns)]`

## Integration Points
- Integrated through compiletest directives embedded at the top or inline in this source.

## Risks
- Reachability warnings depend on diverging-expression analysis and lint placement.
- Feature-gated syntax or APIs may change as unstable language/compiler features evolve.

## Test/Build Signals
- Directive signal: `//@ check-pass`
- Inline diagnostic expectation: `//~^ WARN unreachable pattern`
- Inline diagnostic expectation: `//~| WARN unreachable call`
- Source size: 41 lines; non-comment Rust tokens are present in this listed file only.
