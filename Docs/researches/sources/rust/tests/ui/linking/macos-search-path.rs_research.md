# Research: sources/rust/tests/ui/linking/macos-search-path.rs

## Purpose
Targets platform-specific linker command behavior for Apple-style linkers, search paths, duplicate flags, or cross-compilation. This source is a rustc linking behavior UI test and should be read as part of the Rust UI test suite rather than as reusable library code.

## Important APIs/Data Structures
- Crate-level attributes: #![deny(linker_info)]
- Declared Rust items include fn main.

## Control Flow
- Compiletest first applies directives such as only-apple, compile-flags: -C link-arg=-Wl,-L/no/such/file/or/directory, build-fail, expected diagnostic: ? ERROR search path.
- The crate entry point is `main`; it either stays empty or performs the minimal calls/comparisons needed to trigger the lint or linker path.
- Inline `//~` annotations bind expected diagnostics to the exact declarations or expressions that should trigger them.

## Dependencies
- compile-flags -C link-arg=-Wl,-L/no/such/file/or/directory
- Depends on rustc compiletest link orchestration and the platform linker selected by the directives.

## Integration Points
- Integrates with rustc session option parsing, crate-type selection, metadata propagation, symbol export collection, and platform linker command construction.
- The test is sensitive to how rustc translates attributes or `-C` options into native linker arguments.

## Risks
- Diagnostic wording, span placement, or suggestion applicability changes require synchronized `.stderr` updates even if compiler behavior is correct.
- Native linker differences across GNU, MSVC, MinGW, Apple, or self-contained modes can create false failures if directives are too broad.

## Test/Build Signals
- Compiletest directives: only-apple, compile-flags: -C link-arg=-Wl,-L/no/such/file/or/directory.
- Expected diagnostics include expected ? ERROR search path.
- Failure signal is intentional and must match the annotated diagnostic or runtime/link failure pattern.
