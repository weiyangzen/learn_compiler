# Research: sources/rust/tests/ui/linking/mixed-allocator-shim.rs

## Purpose
Verifies allocator shim emission and linkage when allocator-related crates are mixed. This source is a rustc linking behavior UI test and should be read as part of the Rust UI test suite rather than as reusable library code.

## Important APIs/Data Structures
- Declared Rust items include type staticlib, type will, type will, fn foo.

## Control Flow
- Compiletest first applies directives such as build-pass, compile-flags: --crate-type staticlib,dylib -Zstaticlib-prefer-dynamic, no-prefer-dynamic, needs-crate-type: dylib.
- The test primarily validates successful compilation without relying on runtime behavior.
- The crate is library-like or auxiliary; compiletest consumes its declarations from another test or checks diagnostics during compilation.

## Dependencies
- compile-flags --crate-type staticlib,dylib -Zstaticlib-prefer-dynamic
- needs-crate-type: dylib
- Depends on rustc compiletest link orchestration and the platform linker selected by the directives.

## Integration Points
- Integrates with rustc session option parsing, crate-type selection, metadata propagation, symbol export collection, and platform linker command construction.

## Risks
- Native linker differences across GNU, MSVC, MinGW, Apple, or self-contained modes can create false failures if directives are too broad.

## Test/Build Signals
- Compiletest directives: build-pass, compile-flags: --crate-type staticlib,dylib -Zstaticlib-prefer-dynamic, needs-crate-type: dylib.
- Passing signal is successful compiletest execution under the selected mode and target filters.
