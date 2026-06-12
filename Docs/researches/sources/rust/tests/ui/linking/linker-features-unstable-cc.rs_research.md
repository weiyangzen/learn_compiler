# Research: sources/rust/tests/ui/linking/linker-features-unstable-cc.rs

## Purpose
Checks command-line validation and feature gating for `-Clinker-features` values and linker compatibility. This source is a rustc linking behavior UI test and should be read as part of the Rust UI test suite rather than as reusable library code.

## Important APIs/Data Structures
- Crate-level attributes: #![feature(no_core)], #![no_core]

## Control Flow
- Compiletest first applies directives such as compile-flags: --target=x86_64-unknown-linux-gnu -C linker-features=+cc --crate-type=rlib, needs-llvm-components: x86, expected diagnostic: ? ERROR incorrect value `+cc` for codegen option `linker-features`.
- The crate is library-like or auxiliary; compiletest consumes its declarations from another test or checks diagnostics during compilation.
- Inline `//~` annotations bind expected diagnostics to the exact declarations or expressions that should trigger them.

## Dependencies
- compile-flags --target=x86_64-unknown-linux-gnu -C linker-features=+cc --crate-type=rlib
- needs-llvm-components: x86
- Depends on rustc compiletest link orchestration and the platform linker selected by the directives.

## Integration Points
- Integrates with rustc session option parsing, crate-type selection, metadata propagation, symbol export collection, and platform linker command construction.
- The test is sensitive to how rustc translates attributes or `-C` options into native linker arguments.

## Risks
- Diagnostic wording, span placement, or suggestion applicability changes require synchronized `.stderr` updates even if compiler behavior is correct.
- Native linker differences across GNU, MSVC, MinGW, Apple, or self-contained modes can create false failures if directives are too broad.
- Feature gates are intentional; stabilizing, renaming, or removing a feature gate changes the expected behavior.

## Test/Build Signals
- Compiletest directives: compile-flags: --target=x86_64-unknown-linux-gnu -C linker-features=+cc --crate-type=rlib, needs-llvm-components: x86.
- Expected diagnostics include expected ? ERROR incorrect value `+cc` for codegen option `linker-features`.
- Failure signal is intentional and must match the annotated diagnostic or runtime/link failure pattern.
