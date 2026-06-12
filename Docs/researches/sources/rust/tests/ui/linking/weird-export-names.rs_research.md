# Research: sources/rust/tests/ui/linking/weird-export-names.rs

## Purpose
Verifies exported symbol behavior, including `#[no_mangle]`, executable export settings, stripping, and unusual export names. This source is a rustc linking behavior UI test and should be read as part of the Rust UI test suite rather than as reusable library code.

## Important APIs/Data Structures
- Crate-level attributes: #![crate_type = "cdylib"]
- Linkage/FFI attributes and extern surfaces: extern ABI C, extern ABI C
- Declared Rust items include fn foo, fn bar.

## Control Flow
- Compiletest first applies directives such as build-pass, needs-crate-type: cdylib.
- The test primarily validates successful compilation without relying on runtime behavior.
- The crate is library-like or auxiliary; compiletest consumes its declarations from another test or checks diagnostics during compilation.

## Dependencies
- needs-crate-type: cdylib
- Depends on rustc compiletest link orchestration and the platform linker selected by the directives.

## Integration Points
- Integrates with rustc session option parsing, crate-type selection, metadata propagation, symbol export collection, and platform linker command construction.

## Risks
- Native linker differences across GNU, MSVC, MinGW, Apple, or self-contained modes can create false failures if directives are too broad.
- Unsafe/FFI constructs are present only to exercise compiler validation and should not be treated as production-safe examples.

## Test/Build Signals
- Compiletest directives: build-pass, needs-crate-type: cdylib.
- Passing signal is successful compiletest execution under the selected mode and target filters.
