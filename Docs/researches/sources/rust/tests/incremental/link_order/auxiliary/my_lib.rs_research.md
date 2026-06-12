# Research: sources/rust/tests/incremental/link_order/auxiliary/my_lib.rs

## Purpose
Auxiliary crate or module used by a paired incremental regression test for `link_order`.

## Important APIs/Data Structures
- No substantial public API is exported; the file is mainly a compiletest fixture with attributes and revision gates.

## Control Flow
- Control flow is minimal; the fixture mainly depends on declarations, attributes, and revision-gated definitions.
- Revision-gated blocks, where present, create the before/after program states that populate and then reload the incremental cache.

## Dependencies
- No external crate dependency is declared in this source file.
- Standard library use is limited to the constructs needed by the regression, such as traits, macros, futures, intrinsics, allocation, formatting, or collection APIs.

## Integration Points
- Compiletest directives define revisions and build mode: `no-prefer-dynamic`; `[bfail1] compile-flags: -lbar -lfoo --crate-type lib -Zassert-incr-state=not-loaded`; `[bfail2] compile-flags: -lfoo -lbar --crate-type lib -Zassert-incr-state=not-loaded`.

## Risks
- Failing revisions make diagnostic text and error span comments part of the test contract.

## Test/Build Signals
- directive `no-prefer-dynamic`
- directive `[bfail1] compile-flags: -lbar -lfoo --crate-type lib -Zassert-incr-state=not-loaded`
- directive `[bfail2] compile-flags: -lfoo -lbar --crate-type lib -Zassert-incr-state=not-loaded`

