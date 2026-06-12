# Research: sources/rust/tests/ui/linking/crate-type-invalid-flag-error.rs

## Purpose
Covers a focused rustc linking scenario through compiletest directives and small exported or referenced symbols. This source is a rustc linking behavior UI test and should be read as part of the Rust UI test suite rather than as reusable library code.

## Important APIs/Data Structures
- Declared Rust items include type flag, type dynlib, fn main.

## Control Flow
- Compiletest first applies directives such as compile-flags: --crate-type dynlib, expected diagnostic: ? ERROR unknown crate type: `dynlib`.
- The crate entry point is `main`; it either stays empty or performs the minimal calls/comparisons needed to trigger the lint or linker path.
- Inline `//~` annotations bind expected diagnostics to the exact declarations or expressions that should trigger them.

## Dependencies
- compile-flags --crate-type dynlib
- Depends on rustc compiletest link orchestration and the platform linker selected by the directives.

## Integration Points
- Integrates with rustc session option parsing, crate-type selection, metadata propagation, symbol export collection, and platform linker command construction.

## Risks
- Diagnostic wording, span placement, or suggestion applicability changes require synchronized `.stderr` updates even if compiler behavior is correct.
- Native linker differences across GNU, MSVC, MinGW, Apple, or self-contained modes can create false failures if directives are too broad.

## Test/Build Signals
- Compiletest directives: compile-flags: --crate-type dynlib.
- Expected diagnostics include expected ? ERROR unknown crate type: `dynlib`.
- Failure signal is intentional and must match the annotated diagnostic or runtime/link failure pattern.
