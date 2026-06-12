# Research: sources/rust/tests/ui/linking/executable-no-mangle-strip.rs

## Purpose
Verifies exported symbol behavior, including `#[no_mangle]`, executable export settings, stripping, and unusual export names. This source is a rustc linking behavior UI test and should be read as part of the Rust UI test suite rather than as reusable library code.

## Important APIs/Data Structures
- Crate-level attributes: #![feature(used_with_arg)]
- Linkage/FFI attributes and extern surfaces: extern ABI C
- Declared Rust items include static THIS_SYMBOL_SHOULD_BE_UNDEFINED, static FUNCTION_MARKED_WITH_USED, fn function_marked_with_no_mangle, fn main.
- Export control is exercised through `#[no_mangle]` or no-mangle related compile flags.

## Control Flow
- Compiletest first applies directives such as run-pass, ignore-windows-gnu: only statics marked with used can be GC-ed on windows-gnu, ignore-wasm: wasm, for better or worse, exports all #[no_mangle].
- At least one revision is expected to build and run successfully, making link/load behavior observable beyond type checking.
- The crate entry point is `main`; it either stays empty or performs the minimal calls/comparisons needed to trigger the lint or linker path.

## Dependencies
- Depends on rustc compiletest link orchestration and the platform linker selected by the directives.

## Integration Points
- Integrates with rustc session option parsing, crate-type selection, metadata propagation, symbol export collection, and platform linker command construction.

## Risks
- Native linker differences across GNU, MSVC, MinGW, Apple, or self-contained modes can create false failures if directives are too broad.
- Feature gates are intentional; stabilizing, renaming, or removing a feature gate changes the expected behavior.
- Unsafe/FFI constructs are present only to exercise compiler validation and should not be treated as production-safe examples.

## Test/Build Signals
- Compiletest directives: run-pass, ignore-windows-gnu: only statics marked with used can be GC-ed on windows-gnu, ignore-wasm: wasm, for better or worse, exports all #[no_mangle].
- Passing signal is successful compiletest execution under the selected mode and target filters.
