# Research: sources/rust/tests/ui/recursion/issue-26548-recursion-via-normalize.rs
## Purpose
This file is a recursion, recursion-limit, or recursive-type UI test for `issue 26548 recursion via normalize`. It records compiler behavior for this focused source fixture.

## Important APIs/Data Structures
- declares `Mirror`
- declares `It`
- declares `S`
- declares `main`

## Control Flow
- The file drives behavior through main function, loops/iteration, recursive type/function shape.
- Primary callable bodies include: `main`.

## Dependencies
- No external dependency is visible in the listed source beyond the Rust standard/prelude context and compiletest harness.

## Integration Points
- Integrated as a standalone Rust UI fixture with behavior inferred from code and inline annotations.

## Risks
- Recursion-limit and recursive-type tests depend on cycle detection thresholds and overflow reporting.

## Test/Build Signals
- Inline diagnostic expectation: `//~? ERROR cycle detected when computing layout of `core::option::Option<S>``
- Inline diagnostic expectation: `//~? NOTE see https://rustc-dev-guide.rust-lang.org/overview.html#queries and https://rustc-dev-guide.rust-lang.org/query.html for more information`
- Inline diagnostic expectation: `//~? NOTE ...which requires computing layout of `core::option::Option<<S as Mirror>::It>`...`
- Inline diagnostic expectation: `//~? NOTE ...which again requires computing layout of `core::option::Option<S>`, completing the cycle`
- Inline diagnostic expectation: `//~? NOTE cycle used when computing layout of `core::option::Option<<S as Mirror>::It>``
- Inline diagnostic expectation: `//~^ NOTE ...which requires computing layout of `S`...`
- Source size: 18 lines; non-comment Rust tokens are present in this listed file only.
