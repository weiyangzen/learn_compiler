# Research: sources/rust/tests/ui/linking/rlib-to-dylib-native-deps-inclusion-25185.rs

## Purpose
Regression coverage for native dependency propagation when rlibs are converted into a dylib, using auxiliary crates as link inputs. This source is a rustc linking behavior UI test and should be read as part of the Rust UI test suite rather than as reusable library code.

## Important APIs/Data Structures
- Declared Rust items include fn main.

## Control Flow
- Compiletest first applies directives such as run-pass, aux-build:aux-25185-1.rs, aux-build:aux-25185-2.rs.
- At least one revision is expected to build and run successfully, making link/load behavior observable beyond type checking.
- The crate entry point is `main`; it either stays empty or performs the minimal calls/comparisons needed to trigger the lint or linker path.

## Dependencies
- extern crate aux_25185_2
- aux-build aux-25185-1.rs
- aux-build aux-25185-2.rs
- Depends on rustc compiletest link orchestration and the platform linker selected by the directives.

## Integration Points
- Integrates with rustc session option parsing, crate-type selection, metadata propagation, symbol export collection, and platform linker command construction.
- Uses compiletest auxiliary-build support, so changes to companion crate names or exported symbols can affect this test.

## Risks
- Native linker differences across GNU, MSVC, MinGW, Apple, or self-contained modes can create false failures if directives are too broad.
- Unsafe/FFI constructs are present only to exercise compiler validation and should not be treated as production-safe examples.

## Test/Build Signals
- Compiletest directives: run-pass, aux-build:aux-25185-1.rs, aux-build:aux-25185-2.rs.
- Passing signal is successful compiletest execution under the selected mode and target filters.
