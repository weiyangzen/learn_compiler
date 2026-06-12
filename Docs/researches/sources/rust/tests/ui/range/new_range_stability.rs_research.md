# Research: sources/rust/tests/ui/range/new_range_stability.rs
## Purpose
This file is a range syntax, pattern, or trait UI test for `new range stability`. It records compiler behavior for this focused source fixture. The leading source comment notes: `Stable`.

## Important APIs/Data Structures
- declares `range_inclusive`
- declares `range_to_inclusive`
- declares `range_from`
- declares `range`
- declares `main`

## Control Flow
- The file drives behavior through main function, loops/iteration.
- Primary callable bodies include: `range_inclusive`, `range_to_inclusive`, `range_from`, `range`, `main`.

## Dependencies
- imports `use std::range::{`
- imports `use std::range::legacy; //~ ERROR unstable`

## Integration Points
- Integrated as a standalone Rust UI fixture with behavior inferred from code and inline annotations.

## Risks
- Range parsing, pattern exhaustiveness, and trait-resolution suggestions are tightly coupled to parser precedence and diagnostics.

## Test/Build Signals
- Inline diagnostic expectation: `i.remainder(); //~ ERROR unstable`
- Inline diagnostic expectation: `use std::range::legacy; //~ ERROR unstable`
- Source size: 67 lines; non-comment Rust tokens are present in this listed file only.
