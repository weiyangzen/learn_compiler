# Research: sources/rust/tests/ui/range/range-to-iterator-suggestion-issue-147749.rs
## Purpose
This file is a range syntax, pattern, or trait UI test for `range to iterator suggestion issue 147749`. It records compiler behavior for this focused source fixture. The leading source comment notes: `should not suggest for `iter` method`.

## Important APIs/Data Structures
- declares `main`

## Control Flow
- The file drives behavior through main function, loops/iteration, closures, lifetime/region constraints.
- Primary callable bodies include: `main`.

## Dependencies
- No external dependency is visible in the listed source beyond the Rust standard/prelude context and compiletest harness.

## Integration Points
- Integrated as a standalone Rust UI fixture with behavior inferred from code and inline annotations.

## Risks
- Range parsing, pattern exhaustiveness, and trait-resolution suggestions are tightly coupled to parser precedence and diagnostics.

## Test/Build Signals
- Inline diagnostic expectation: `//~^ ERROR `RangeTo<{integer}>` is not an iterator`
- Inline diagnostic expectation: `//~| HELP consider using a bounded `Range` by adding a concrete starting value`
- Inline diagnostic expectation: `//~^ ERROR `std::ops::RangeToInclusive<{integer}>` is not an iterator`
- Inline diagnostic expectation: `//~| HELP consider using a bounded `RangeInclusive` by adding a concrete starting value`
- Inline diagnostic expectation: `//~^ ERROR no method named `iter` found`
- Inline diagnostic expectation: `//~^ ERROR `RangeTo<char>` is not an iterator`
- Inline diagnostic expectation: `//~^ ERROR `std::ops::RangeToInclusive<char>` is not an iterator`
- Source size: 38 lines; non-comment Rust tokens are present in this listed file only.
