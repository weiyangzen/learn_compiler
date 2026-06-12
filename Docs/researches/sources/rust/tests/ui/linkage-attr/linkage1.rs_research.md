# Research: sources/rust/tests/ui/linkage-attr/linkage1.rs
## Purpose
This UI test covers `#[linkage]`, `#[link_section]`, extern statics/functions, and backend symbol linkage attribute behavior. The file comment notes: It appears that the --as-needed flag to linkers will not pull in a dynamic library unless it satisfies a non weak undefined symbol. The 'other' crate is compiled as a dynamic library where it would only be used for a

## Important APIs/Data Structures
Top-level declarations include static `foo`, static `something_that_should_never_exist`, fn `main`. Relevant crate/item attributes include `feature(linkage)`, `linkage = "extern_weak"`, `linkage = "extern_weak"`.

Key declared items:
- `static foo`
- `static something_that_should_never_exist`
- `fn main`

## Control Flow
The test enters through `main`, constructing or referencing the declared items so the compiler must type-check, lay out, link, or diagnose them. The compiler validates attributes on statics/functions and carries accepted linkage or section metadata toward codegen.

## Dependencies
- `extern crate linkage1 as other`
- `feature linkage`

## Integration Points
Runs under the Rust UI test harness from its source path; inline comments specify expected compile mode and diagnostics. Connects to attribute validation, symbol visibility, LLVM/backend linkage emission, and platform-specific section handling.

## Risks
- uses unstable feature gates, so parser/type-system changes can alter both behavior and diagnostics.
- auxiliary-crate compilation order and crate metadata are part of the test surface.
- backend-specific linkage support and symbol visibility rules can differ by platform.

## Test/Build Signals
No explicit UI run directive is present; default UI compile-fail/check behavior is inferred by the harness and inline expectations. No inline `ERROR` markers were found in the listed source, suggesting a pass-style test or diagnostics captured externally by harness mode. The file uses Rust UI annotation comments, so span placement is part of the build signal.
