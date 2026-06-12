# Research: sources/rust/tests/ui/regions/closure-prop-issue-104477-case1.rs
## Purpose
This file is a region/lifetime UI test for `closure prop issue 104477 case1`. It expected to type-check successfully. The leading source comment notes: `This checks that the compiler does not require that 'a: 'b. '_ has 'a and 'b as non-local`.

## Important APIs/Data Structures
- declares `MyTy`
- declares `wf`
- declares `test`
- declares `main`

## Control Flow
- The file drives behavior through main function, closures, lifetime/region constraints.
- Primary callable bodies include: `wf`, `test`, `main`.

## Dependencies
- No external dependency is visible in the listed source beyond the Rust standard/prelude context and compiletest harness.

## Integration Points
- Integrated through compiletest directives embedded at the top or inline in this source.

## Risks
- Borrow-checker and lifetime diagnostics can shift when inference, region propagation, or suggestion logic changes.

## Test/Build Signals
- Directive signal: `//@ check-pass`
- Source size: 14 lines; non-comment Rust tokens are present in this listed file only.
