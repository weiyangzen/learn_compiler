# Research: sources/rust/tests/ui/query-system/query_depth.rs
## Purpose
This file is a query-system cycle/diagnostic regression test for `query depth`. It expected to fail compilation.

## Important APIs/Data Structures
- declares `Byte`
- declares `main`

## Control Flow
- The file drives behavior through main function, macro expansion.
- Primary callable bodies include: `main`.

## Dependencies
- No external dependency is visible in the listed source beyond the Rust standard/prelude context and compiletest harness.

## Integration Points
- Integrated through compiletest directives embedded at the top or inline in this source.

## Risks
- Query-cycle output is prone to changes in dependency ordering and diagnostic rendering.

## Test/Build Signals
- Directive signal: `//@ build-fail`
- Inline diagnostic expectation: `//~? ERROR: queries overflow the depth limit!`
- Source size: 31 lines; non-comment Rust tokens are present in this listed file only.
