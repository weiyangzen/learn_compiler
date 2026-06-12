# Research: sources/rust/tests/ui/linkage-attr/incompatible-flavor.rs
## Purpose
This UI test covers `#[linkage]`, `#[link_section]`, extern statics/functions, and backend symbol linkage attribute behavior. It is expected to emit diagnostics annotated in the source.

## Important APIs/Data Structures
The file relies mostly on expressions, attributes, or malformed syntax rather than many named APIs. Relevant crate/item attributes include `feature(no_core)`, `no_core`.

## Control Flow
The compiler harness processes item declarations directly; behavior is triggered during parsing, lowering, type checking, layout, or codegen as applicable. The compiler validates attributes on statics/functions and carries accepted linkage or section metadata toward codegen. The source contains 1 inline expected diagnostic marker(s), so the negative path is part of the intended control flow.

## Dependencies
- `feature no_core`

## Integration Points
Runs under the Rust UI test harness from its source path; inline comments specify expected compile mode and diagnostics. Connects to attribute validation, symbol visibility, LLVM/backend linkage emission, and platform-specific section handling.

## Risks
- uses unstable feature gates, so parser/type-system changes can alter both behavior and diagnostics.
- diagnostic wording or span changes can break the UI expectation even when compiler behavior is still correct.
- backend-specific linkage support and symbol visibility rules can differ by platform.

## Test/Build Signals
No explicit UI run directive is present; default UI compile-fail/check behavior is inferred by the harness and inline expectations. Inline diagnostic markers: 1 total; samples: `~? ERROR linker flavor `msvc` is incompatible with the current target`. The file uses Rust UI annotation comments, so span placement is part of the build signal.
