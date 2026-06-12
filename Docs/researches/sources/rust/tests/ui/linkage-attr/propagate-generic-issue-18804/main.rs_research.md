# Research: sources/rust/tests/ui/linkage-attr/propagate-generic-issue-18804/main.rs
## Purpose
This UI test covers `#[linkage]`, `#[link_section]`, extern statics/functions, and backend symbol linkage attribute behavior. The file comment notes: Test for issue #18804, #[linkage] does not propagate through generic functions. Failure results in a linker error. rust-lang/rust#56772: nikic says we need this to be proper test.

## Important APIs/Data Structures
Top-level declarations include fn `main`.

Key declared items:
- `fn main`

## Control Flow
The test enters through `main`, constructing or referencing the declared items so the compiler must type-check, lay out, link, or diagnose them. The compiler validates attributes on statics/functions and carries accepted linkage or section metadata toward codegen.

## Dependencies
- `extern crate lib`

## Integration Points
Runs under the Rust UI test harness from its source path; inline comments specify expected compile mode and diagnostics. Connects to attribute validation, symbol visibility, LLVM/backend linkage emission, and platform-specific section handling.

## Risks
- auxiliary-crate compilation order and crate metadata are part of the test surface.
- backend-specific linkage support and symbol visibility rules can differ by platform.

## Test/Build Signals
No explicit UI run directive is present; default UI compile-fail/check behavior is inferred by the harness and inline expectations. No inline `ERROR` markers were found in the listed source, suggesting a pass-style test or diagnostics captured externally by harness mode. The file uses Rust UI annotation comments, so span placement is part of the build signal.
