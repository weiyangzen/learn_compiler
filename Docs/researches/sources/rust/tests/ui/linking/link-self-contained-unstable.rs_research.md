# Research: sources/rust/tests/ui/linking/link-self-contained-unstable.rs

## Purpose
Checks command-line validation for `-Clink-self-contained` values, consistency rules, feature gating, or linker restrictions. This source is a rustc linking behavior UI test and should be read as part of the Rust UI test suite rather than as reusable library code.

## Important APIs/Data Structures
- Declared Rust items include fn main.

## Control Flow
- Compiletest first applies directives such as revisions: crto libc unwind sanitizers mingw, [crto] compile-flags: -Clink-self-contained=+crto, [libc] compile-flags: -Clink-self-contained=-libc, [unwind] compile-flags: -Clink-self-contained=+unwind, [sanitizers] compile-flags: -Clink-self-contained=-sanitizers, [mingw] compile-flags: -Clink-self-contained=+mingw, expected diagnostic: ? ERROR only `-C link-self-contained` values `y`/`yes`/`on`/`n`/`no`/`off`/`-linker` are stable.
- The same source is compiled under multiple revisions, so `cfg`/`cfg_attr` branches select different attributes or command-line expectations.
- The crate entry point is `main`; it either stays empty or performs the minimal calls/comparisons needed to trigger the lint or linker path.
- Inline `//~` annotations bind expected diagnostics to the exact declarations or expressions that should trigger them.

## Dependencies
- Depends on rustc compiletest link orchestration and the platform linker selected by the directives.

## Integration Points
- Integrates with rustc session option parsing, crate-type selection, metadata propagation, symbol export collection, and platform linker command construction.
- Revision names are public integration points because they drive `cfg` values and expected stderr/run outcomes.
- The test is sensitive to how rustc translates attributes or `-C` options into native linker arguments.

## Risks
- Diagnostic wording, span placement, or suggestion applicability changes require synchronized `.stderr` updates even if compiler behavior is correct.
- Native linker differences across GNU, MSVC, MinGW, Apple, or self-contained modes can create false failures if directives are too broad.

## Test/Build Signals
- Compiletest directives: revisions: crto libc unwind sanitizers mingw, [crto] compile-flags: -Clink-self-contained=+crto, [libc] compile-flags: -Clink-self-contained=-libc, [unwind] compile-flags: -Clink-self-contained=+unwind, [sanitizers] compile-flags: -Clink-self-contained=-sanitizers, [mingw] compile-flags: -Clink-self-contained=+mingw.
- Expected diagnostics include expected ? ERROR only `-C link-self-contained` values `y`/`yes`/`on`/`n`/`no`/`off`/`-linker` are stable.
- Failure signal is intentional and must match the annotated diagnostic or runtime/link failure pattern.
