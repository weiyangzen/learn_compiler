# Research: sources/rust/tests/ui/query-system/query-cycle-printing-issue-151226.rs
## Purpose
This file is a query-system cycle/diagnostic regression test for `query cycle printing issue 151226`. It records compiler behavior for this focused source fixture.

## Important APIs/Data Structures
- declares `A`
- declares `main`

## Control Flow
- The file drives behavior through main function, macro expansion.
- Primary callable bodies include: `main`.

## Dependencies
- No external dependency is visible in the listed source beyond the Rust standard/prelude context and compiletest harness.

## Integration Points
- Integrated as a standalone Rust UI fixture with behavior inferred from code and inline annotations.

## Risks
- Query-cycle output is prone to changes in dependency ordering and diagnostic rendering.

## Test/Build Signals
- Inline diagnostic expectation: `//~^ ERROR recursive type `A` has infinite size`
- Source size: 6 lines; non-comment Rust tokens are present in this listed file only.
