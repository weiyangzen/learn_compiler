# Research: sources/rust/tests/ui/pub/pub-restricted-error.rs
## Purpose
This file is a visibility and public interface UI test for `pub restricted error`. It records compiler behavior for this focused source fixture.

## Important APIs/Data Structures
- declares `Bar`
- declares `Foo`
- declares `main`

## Control Flow
- The file drives behavior through main function.
- Primary callable bodies include: `main`.

## Dependencies
- No external dependency is visible in the listed source beyond the Rust standard/prelude context and compiletest harness.

## Integration Points
- Integrated as a standalone Rust UI fixture with behavior inferred from code and inline annotations.

## Risks
- Visibility diagnostics depend on precise privacy reachability and path-resolution wording.

## Test/Build Signals
- Inline diagnostic expectation: `pub(crate) () foo: usize, //~ ERROR expected identifier`
- Source size: 7 lines; non-comment Rust tokens are present in this listed file only.
