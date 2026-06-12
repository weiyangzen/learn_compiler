# Research: sources/rust/tests/ui/linking/cdylib-no-mangle.rs

## Purpose
Verifies exported symbol behavior, including `#[no_mangle]`, executable export settings, stripping, and unusual export names. This source is a rustc linking behavior UI test and should be read as part of the Rust UI test suite rather than as reusable library code.

## Important APIs/Data Structures
- Crate-level attributes: #![crate_type = "cdylib"]
- Linkage/FFI attributes and extern surfaces: extern ABI C
- Declared Rust items include static THIS_SYMBOL_SHOULD_BE_UNDEFINED, fn function_marked_with_no_mangle.
- Export control is exercised through `#[no_mangle]` or no-mangle related compile flags.

## Control Flow
- Compiletest first applies directives such as only-apple, build-fail, dont-check-compiler-stderr, dont-check-compiler-stdout, expected diagnostic: ? ERROR linking.
- The crate is library-like or auxiliary; compiletest consumes its declarations from another test or checks diagnostics during compilation.
- Inline `//~` annotations bind expected diagnostics to the exact declarations or expressions that should trigger them.

## Dependencies
- Depends on rustc compiletest link orchestration and the platform linker selected by the directives.

## Integration Points
- Integrates with rustc session option parsing, crate-type selection, metadata propagation, symbol export collection, and platform linker command construction.

## Risks
- Diagnostic wording, span placement, or suggestion applicability changes require synchronized `.stderr` updates even if compiler behavior is correct.
- Native linker differences across GNU, MSVC, MinGW, Apple, or self-contained modes can create false failures if directives are too broad.
- Unsafe/FFI constructs are present only to exercise compiler validation and should not be treated as production-safe examples.

## Test/Build Signals
- Compiletest directives: only-apple.
- Expected diagnostics include expected ? ERROR linking.
- Failure signal is intentional and must match the annotated diagnostic or runtime/link failure pattern.
