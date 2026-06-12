# Research: sources/rust/tests/ui/linking/linker-features-malformed.rs

## Purpose
Checks command-line validation and feature gating for `-Clinker-features` values and linker compatibility. This source is a rustc linking behavior UI test and should be read as part of the Rust UI test suite rather than as reusable library code.

## Important APIs/Data Structures
- Declared Rust items include fn main.

## Control Flow
- Compiletest first applies directives such as revisions: no_value, [no_value] compile-flags: -Clinker-features=, revisions: invalid_modifier, [invalid_modifier] compile-flags: -Clinker-features=*lld, revisions: unknown_value, [unknown_value] compile-flags: -Clinker-features=unknown, revisions: unknown_modifier_value, [unknown_modifier_value] compile-flags: -Clinker-features=-unknown.
- The same source is compiled under multiple revisions, so `cfg`/`cfg_attr` branches select different attributes or command-line expectations.
- The crate entry point is `main`; it either stays empty or performs the minimal calls/comparisons needed to trigger the lint or linker path.

## Dependencies
- Depends on rustc compiletest link orchestration and the platform linker selected by the directives.

## Integration Points
- Integrates with rustc session option parsing, crate-type selection, metadata propagation, symbol export collection, and platform linker command construction.
- Revision names are public integration points because they drive `cfg` values and expected stderr/run outcomes.
- The test is sensitive to how rustc translates attributes or `-C` options into native linker arguments.

## Risks
- Native linker differences across GNU, MSVC, MinGW, Apple, or self-contained modes can create false failures if directives are too broad.

## Test/Build Signals
- Compiletest directives: revisions: no_value, [no_value] compile-flags: -Clinker-features=, revisions: invalid_modifier, [invalid_modifier] compile-flags: -Clinker-features=*lld, revisions: unknown_value, [unknown_value] compile-flags: -Clinker-features=unknown, revisions: unknown_modifier_value, [unknown_modifier_value] compile-flags: -Clinker-features=-unknown, revisions: unknown_boolean, [unknown_boolean] compile-flags: -Clinker-features=maybe.
- Expected diagnostics include //[no_value]~? ERROR incorrect value `` for codegen option `linker-features`, //[invalid_modifier]~? ERROR incorrect value `*lld` for codegen option `linker-features`, //[unknown_value]~? ERROR incorrect value `unknown` for codegen option `linker-features`, //[unknown_modifier_value]~? ERROR incorrect value `-unknown` for codegen option `linker-features`, //[unknown_boolean]~? ERROR incorrect value `maybe` for codegen option `linker-features`, //[invalid_separator]~? ERROR incorrect value `-lld@+lld` for codegen option `linker-features`.
- Failure signal is intentional and must match the annotated diagnostic or runtime/link failure pattern.
