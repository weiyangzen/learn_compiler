# Research: sources/rust/tests/ui/reachable/unreachable-by-call-arguments-issue-139627.rs
## Purpose
This file is a reachability and unreachable-code UI test for `unreachable by call arguments issue 139627`. It expected to type-check successfully.

## Important APIs/Data Structures
- declares `Void`
- declares `S`
- declares `foo`
- declares `main`

## Control Flow
- The file drives behavior through main function.
- Primary callable bodies include: `foo`, `main`.

## Dependencies
- attribute `#![deny(unreachable_code)]`
- attribute `#![deny(unused)]`

## Integration Points
- Integrated through compiletest directives embedded at the top or inline in this source.

## Risks
- Reachability warnings depend on diverging-expression analysis and lint placement.

## Test/Build Signals
- Directive signal: `//@ check-pass`
- Source size: 16 lines; non-comment Rust tokens are present in this listed file only.
