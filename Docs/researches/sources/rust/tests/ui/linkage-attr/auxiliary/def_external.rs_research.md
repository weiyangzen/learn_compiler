# Research: sources/rust/tests/ui/linkage-attr/auxiliary/def_external.rs
## Purpose
This UI test covers `#[linkage]`, `#[link_section]`, extern statics/functions, and backend symbol linkage attribute behavior. It is an auxiliary crate consumed by another UI test rather than a standalone top-level scenario.

## Important APIs/Data Structures
Top-level declarations include static `EXTERN`. Relevant crate/item attributes include `feature(linkage)`, `crate_type = "lib"`, `linkage="external"`.

Key declared items:
- `static EXTERN`

## Control Flow
The compiler harness processes item declarations directly; behavior is triggered during parsing, lowering, type checking, layout, or codegen as applicable. The compiler validates attributes on statics/functions and carries accepted linkage or section metadata toward codegen.

## Dependencies
- `feature linkage`

## Integration Points
Runs under the Rust UI test harness from its source path; inline comments specify expected compile mode and diagnostics. Integrates with companion auxiliary crates through `aux-build`/`extern crate` metadata rather than Cargo package wiring. Connects to attribute validation, symbol visibility, LLVM/backend linkage emission, and platform-specific section handling.

## Risks
- uses unstable feature gates, so parser/type-system changes can alter both behavior and diagnostics.
- backend-specific linkage support and symbol visibility rules can differ by platform.

## Test/Build Signals
No explicit UI run directive is present; default UI compile-fail/check behavior is inferred by the harness and inline expectations. No inline `ERROR` markers were found in the listed source, suggesting a pass-style test or diagnostics captured externally by harness mode.
