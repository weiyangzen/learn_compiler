# Research: sources/rust-clippy/tests/ui/asm_syntax_x86.rs

## Purpose
Clippy UI fixture for compile-test diagnostics and suggestion stability; directly names Clippy lints such as `inline_asm_x86_intel_syntax`, and `inline_asm_x86_att_syntax`.

## Important APIs/Data Structures
functions: `use_asm`, and `main`; macro invocations/definitions: `asm!`, and `global_asm!`; crate/item attributes include `warn(clippy::inline_asm_x86_intel_syntax)`, and `warn(clippy::inline_asm_x86_att_syntax)`.

## Control Flow
`main` is the primary compile-test entry point; it sequences representative expressions rather than implementing runtime behavior; helper functions provide alternate lint contexts, generic signatures, trait methods, or suppression cases.

## Dependencies
uses `std::arch::{asm, global_asm}`.

## Integration Points
compile-test directives are embedded, including `//@only-target: i686 x86_64`, `//~^ inline_asm_x86_intel_syntax`, and `//~^ inline_asm_x86_att_syntax`; integrates with Clippy UI testing through expected diagnostics, revisions, and stderr normalization.

## Risks
renaming or reclassifying the referenced lint names would require fixture and expected-output updates; small syntax edits may intentionally affect exact diagnostic spans and suggestion applicability.

## Test/Build Signals
the `//@` and `//~` comments are compile-test signals for revisions, auxiliary builds, and diagnostic expectations; passing behavior is checked by the regular Clippy UI compile-test harness and expected output files; source size is 1374 bytes across 60 lines.
