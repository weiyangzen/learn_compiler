# Research: sources/rust/tests/ui/raw-ref-op/amp-raw-without-mut-const-is-a-normal-borrow.rs
## Purpose
This file is a raw reference operator UI test for `amp raw without mut const is a normal borrow`. It expected to type-check successfully. The leading source comment notes: `! The token sequence `&raw` *only* starts a raw borrow expr if it's immediately`.

## Important APIs/Data Structures
- declares `main`
- declares `check`

## Control Flow
- The file drives behavior through main function, closures, macro expansion, lifetime/region constraints.
- Primary callable bodies include: `main`.
- The control path deliberately reaches an error, panic, or explicit exit condition to test emitted status/diagnostics.

## Dependencies
- No external dependency is visible in the listed source beyond the Rust standard/prelude context and compiletest harness.

## Integration Points
- Integrated through compiletest directives embedded at the top or inline in this source.

## Risks
- The primary risk is accidental drift in parser/type-checker/lint diagnostics not reflected in this focused fixture.

## Test/Build Signals
- Directive signal: `//@ check-pass`
- Source size: 30 lines; non-comment Rust tokens are present in this listed file only.
