# Research: sources/rust/tests/ui/pub/pub-restricted-error-fn.rs
## Purpose
This file is a visibility and public interface UI test for `pub restricted error fn`. It records compiler behavior for this focused source fixture.

## Important APIs/Data Structures
- declares `foo`

## Control Flow
- Primary callable bodies include: `foo`.

## Dependencies
- No external dependency is visible in the listed source beyond the Rust standard/prelude context and compiletest harness.

## Integration Points
- Integrated as a standalone Rust UI fixture with behavior inferred from code and inline annotations.

## Risks
- Visibility diagnostics depend on precise privacy reachability and path-resolution wording.

## Test/Build Signals
- Inline diagnostic expectation: `pub(crate) () fn foo() {} //~ ERROR visibility `pub(crate)` is not followed by an item`
- Inline diagnostic expectation: `//~^ ERROR expected item, found `(``
- Source size: 2 lines; non-comment Rust tokens are present in this listed file only.
