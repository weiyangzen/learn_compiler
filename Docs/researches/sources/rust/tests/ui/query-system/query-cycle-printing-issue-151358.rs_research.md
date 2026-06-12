# Research: sources/rust/tests/ui/query-system/query-cycle-printing-issue-151358.rs
## Purpose
This file is a query-system cycle/diagnostic regression test for `query cycle printing issue 151358`. It records compiler behavior for this focused source fixture.

## Important APIs/Data Structures
- declares `Default`
- declares `main`

## Control Flow
- The file drives behavior through main function, macro expansion.
- Primary callable bodies include: `main`.

## Dependencies
- imports `use std::num::NonZero;`

## Integration Points
- Integrated as a standalone Rust UI fixture with behavior inferred from code and inline annotations.

## Risks
- Query-cycle output is prone to changes in dependency ordering and diagnostic rendering.

## Test/Build Signals
- Inline diagnostic expectation: `//~ ERROR: cycle when printing cycle detected`
- Inline diagnostic expectation: `//~^ ERROR: cycle detected`
- Source size: 8 lines; non-comment Rust tokens are present in this listed file only.
