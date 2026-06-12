# Research: sources/rust/tests/ui/linkage-attr/common-linkage-non-zero-init.rs
## Purpose
This UI test covers `#[linkage]`, `#[link_section]`, extern statics/functions, and backend symbol linkage attribute behavior. The file comment notes: This test verifies that we continue to hit the LLVM error for common linkage with non-zero initializers, since it generates invalid LLVM IR. Linkages are internal features marked as perma-unstable, so we don't need to fi

## Important APIs/Data Structures
Top-level declarations include static `TEST`. Relevant crate/item attributes include `crate_type="lib"`, `feature(linkage)`, `linkage = "common"`.

Key declared items:
- `static TEST`

## Control Flow
The compiler harness processes item declarations directly; behavior is triggered during parsing, lowering, type checking, layout, or codegen as applicable. The compiler validates attributes on statics/functions and carries accepted linkage or section metadata toward codegen.

## Dependencies
- `feature linkage`

## Integration Points
Runs under the Rust UI test harness from its source path; inline comments specify expected compile mode and diagnostics. Connects to attribute validation, symbol visibility, LLVM/backend linkage emission, and platform-specific section handling.

## Risks
- uses unstable feature gates, so parser/type-system changes can alter both behavior and diagnostics.
- backend-specific linkage support and symbol visibility rules can differ by platform.

## Test/Build Signals
No explicit UI run directive is present; default UI compile-fail/check behavior is inferred by the harness and inline expectations. No inline `ERROR` markers were found in the listed source, suggesting a pass-style test or diagnostics captured externally by harness mode. The file uses Rust UI annotation comments, so span placement is part of the build signal.
