# Research: sources/rust/tests/ui/raw-ref-op/unusual_locations.rs
## Purpose
This file is a raw reference operator UI test for `unusual locations`. It expected to type-check successfully; contains unsafe/raw-pointer surface.

## Important APIs/Data Structures
- declares `main`

## Control Flow
- The file drives behavior through main function, match expressions, macro expansion, raw pointer or unsafe operations.
- Primary callable bodies include: `main`.

## Dependencies
- No external dependency is visible in the listed source beyond the Rust standard/prelude context and compiletest harness.

## Integration Points
- Integrated through compiletest directives embedded at the top or inline in this source.

## Risks
- Unsafe/raw-pointer cases rely on exact aliasing, validity, and representation rules; small MIR or optimizer changes may alter diagnostics or behavior.

## Test/Build Signals
- Directive signal: `//@ check-pass`
- Source size: 20 lines; non-comment Rust tokens are present in this listed file only.
