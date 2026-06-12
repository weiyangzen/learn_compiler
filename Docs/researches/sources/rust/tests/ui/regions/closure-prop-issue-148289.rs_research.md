# Research: sources/rust/tests/ui/regions/closure-prop-issue-148289.rs
## Purpose
This file is a region/lifetime UI test for `closure prop issue 148289`. It expected to type-check successfully; contains unsafe/raw-pointer surface. The leading source comment notes: `This test checks that the compiler does not propagate 'd: 'c when propagating region errors`.

## Important APIs/Data Structures
- declares `Inv`
- declares `outlived_by`
- declares `OutlivedBy`
- declares `closure_arg`
- declares `foo`
- declares `main`

## Control Flow
- The file drives behavior through main function, loops/iteration, closures, raw pointer or unsafe operations, lifetime/region constraints.
- Primary callable bodies include: `outlived_by`, `closure_arg`, `foo`, `main`.

## Dependencies
- No external dependency is visible in the listed source beyond the Rust standard/prelude context and compiletest harness.

## Integration Points
- Integrated through compiletest directives embedded at the top or inline in this source.

## Risks
- Unsafe/raw-pointer cases rely on exact aliasing, validity, and representation rules; small MIR or optimizer changes may alter diagnostics or behavior.
- Borrow-checker and lifetime diagnostics can shift when inference, region propagation, or suggestion logic changes.

## Test/Build Signals
- Directive signal: `//@ check-pass`
- Source size: 26 lines; non-comment Rust tokens are present in this listed file only.
