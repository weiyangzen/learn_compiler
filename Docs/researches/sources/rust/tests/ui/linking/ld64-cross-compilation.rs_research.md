# Research: sources/rust/tests/ui/linking/ld64-cross-compilation.rs

## Purpose
Targets platform-specific linker command behavior for Apple-style linkers, search paths, duplicate flags, or cross-compilation. This source is a rustc linking behavior UI test and should be read as part of the Rust UI test suite rather than as reusable library code.

## Important APIs/Data Structures
- Crate-level attributes: #![allow(linker_messages)]
- Lint knobs referenced: lint linker_messages
- Declared Rust items include fn main, fn broken_func.

## Control Flow
- Compiletest first applies directives such as compile-flags: -Copt-level=3 -Ccodegen-units=256 -Clink-arg=-ld_classic, run-pass, only-x86_64-apple-darwin.
- At least one revision is expected to build and run successfully, making link/load behavior observable beyond type checking.
- The crate entry point is `main`; it either stays empty or performs the minimal calls/comparisons needed to trigger the lint or linker path.

## Dependencies
- compile-flags -Copt-level=3 -Ccodegen-units=256 -Clink-arg=-ld_classic
- Depends on rustc compiletest link orchestration and the platform linker selected by the directives.
- Uses standard library APIs or marker/types visible in the source.

## Integration Points
- Integrates with rustc session option parsing, crate-type selection, metadata propagation, symbol export collection, and platform linker command construction.
- The test is sensitive to how rustc translates attributes or `-C` options into native linker arguments.

## Risks
- Native linker differences across GNU, MSVC, MinGW, Apple, or self-contained modes can create false failures if directives are too broad.

## Test/Build Signals
- Compiletest directives: compile-flags: -Copt-level=3 -Ccodegen-units=256 -Clink-arg=-ld_classic, run-pass, only-x86_64-apple-darwin.
- Passing signal is successful compiletest execution under the selected mode and target filters.
