# Research: sources/rust/tests/ui/linking/link-self-contained-malformed.rs

## Purpose
Checks command-line validation for `-Clink-self-contained` values, consistency rules, feature gating, or linker restrictions. This source is a rustc linking behavior UI test and should be read as part of the Rust UI test suite rather than as reusable library code.

## Important APIs/Data Structures
- Declared Rust items include fn main.

## Control Flow
- Compiletest first applies directives such as revisions: no_value, [no_value] compile-flags: -Clink-self-contained=, revisions: invalid_modifier, [invalid_modifier] compile-flags: -Clink-self-contained=*lld, revisions: unknown_value, [unknown_value] compile-flags: -Clink-self-contained=unknown, revisions: unknown_modifier_value, [unknown_modifier_value] compile-flags: -Clink-self-contained=-unknown.
- The same source is compiled under multiple revisions, so `cfg`/`cfg_attr` branches select different attributes or command-line expectations.
- The crate entry point is `main`; it either stays empty or performs the minimal calls/comparisons needed to trigger the lint or linker path.

## Dependencies
- Depends on rustc compiletest link orchestration and the platform linker selected by the directives.

## Integration Points
- Integrates with rustc session option parsing, crate-type selection, metadata propagation, symbol export collection, and platform linker command construction.
- Revision names are public integration points because they drive `cfg` values and expected stderr/run outcomes.

## Risks
- Native linker differences across GNU, MSVC, MinGW, Apple, or self-contained modes can create false failures if directives are too broad.

## Test/Build Signals
- Compiletest directives: revisions: no_value, [no_value] compile-flags: -Clink-self-contained=, revisions: invalid_modifier, [invalid_modifier] compile-flags: -Clink-self-contained=*lld, revisions: unknown_value, [unknown_value] compile-flags: -Clink-self-contained=unknown, revisions: unknown_modifier_value, [unknown_modifier_value] compile-flags: -Clink-self-contained=-unknown, revisions: unknown_boolean, [unknown_boolean] compile-flags: -Clink-self-contained=maybe.
- Expected diagnostics include //[no_value]~? ERROR incorrect value `` for codegen option `link-self-contained`, //[invalid_modifier]~? ERROR incorrect value `*lld` for codegen option `link-self-contained`, //[unknown_value]~? ERROR incorrect value `unknown` for codegen option `link-self-contained`, //[unknown_modifier_value]~? ERROR incorrect value `-unknown` for codegen option `link-self-contained`, //[unknown_boolean]~? ERROR incorrect value `maybe` for codegen option `link-self-contained`.
- Failure signal is intentional and must match the annotated diagnostic or runtime/link failure pattern.
