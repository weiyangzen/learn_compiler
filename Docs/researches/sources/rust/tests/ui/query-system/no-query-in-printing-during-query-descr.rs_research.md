# Research: sources/rust/tests/ui/query-system/no-query-in-printing-during-query-descr.rs
## Purpose
This file is a query-system cycle/diagnostic regression test for `no query in printing during query descr`. It records compiler behavior for this focused source fixture.

## Important APIs/Data Structures
- declares `a`
- declares `main`

## Control Flow
- The file drives behavior through main function, loops/iteration.
- Primary callable bodies include: `a`, `main`.

## Dependencies
- No external dependency is visible in the listed source beyond the Rust standard/prelude context and compiletest harness.

## Integration Points
- Integrated as a standalone Rust UI fixture with behavior inferred from code and inline annotations.

## Risks
- Query-cycle output is prone to changes in dependency ordering and diagnostic rendering.

## Test/Build Signals
- Inline diagnostic expectation: `//~^ ERROR the placeholder `_` is not allowed within types on item signatures for return types`
- Source size: 6 lines; non-comment Rust tokens are present in this listed file only.
