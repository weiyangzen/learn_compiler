# Research: sources/rust/tests/ui/reachable/auxiliary/foreign-priv-aux.rs
## Purpose
This file is a reachability and unreachable-code UI test for `foreign priv aux`. It records compiler behavior for this focused source fixture.

## Important APIs/Data Structures
- declares `PrivTrait`
- declares `priv_fn`
- declares `ImplPrivTrait`
- declares `Wrapper`
- declares `PubTrait`
- declares `pub_fn`

## Control Flow
- The file drives behavior through loops/iteration.
- Primary callable bodies include: `priv_fn`, `pub_fn`.

## Dependencies
- No external dependency is visible in the listed source beyond the Rust standard/prelude context and compiletest harness.

## Integration Points
- Integrated as a standalone Rust UI fixture with behavior inferred from code and inline annotations.
- Lives under an auxiliary directory, so other UI tests can compile it as a helper crate.

## Risks
- Reachability warnings depend on diverging-expression analysis and lint placement.

## Test/Build Signals
- Source size: 21 lines; non-comment Rust tokens are present in this listed file only.
