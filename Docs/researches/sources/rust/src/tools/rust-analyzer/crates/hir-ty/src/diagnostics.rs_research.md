# Research: sources/rust/src/tools/rust-analyzer/crates/hir-ty/src/diagnostics.rs

## Purpose
`diagnostics.rs` is the small public facade for type-inference-based diagnostics in `hir-ty`. It declares the diagnostic submodules and re-exports the diagnostic entrypoints and result types consumed by higher layers.

## Important APIs/Data Structures
- Submodules: `decl_check`, `expr`, `match_check`, and `unsafe_check`.
- Re-exported declaration diagnostics: `CaseType`, `IncorrectCase`, and `incorrect_case`.
- Re-exported expression diagnostics: `BodyValidationDiagnostic`, `record_literal_missing_fields`, and `record_pattern_missing_fields`.
- Re-exported unsafe diagnostics: `InsideUnsafeBlock`, `UnsafetyReason`, `missing_unsafe`, `unsafe_operations`, and `unsafe_operations_for_body`.

## Control Flow
This file has no runtime algorithm of its own. Its control flow is module organization: it makes private implementation modules visible through a curated public API while keeping lower-level match checking private to the diagnostics implementation.

## Dependencies
- The file depends only on the sibling modules it declares.
- Downstream callers depend on this facade rather than importing individual diagnostic implementation modules directly.

## Integration Points
- Declaration-case checks enter through `incorrect_case`.
- Body validation enters through `BodyValidationDiagnostic::collect` after importing the re-exported enum.
- Unsafe checks enter through `missing_unsafe` for diagnostics and through `unsafe_operations*` for lower-level unsafe-operation enumeration.
- `match_check` is intentionally not re-exported except through expression diagnostics, which use it internally for exhaustiveness and usefulness checks.

## Risks
- Re-export changes are API changes for all users of `crate::diagnostics`.
- Keeping `match_check` private means external callers cannot directly recover lower-level pattern-analysis details without expanding this facade.
- The facade can hide module coupling; changing one diagnostic module can affect public imports through this file.

## Test/Build Signals
- Successful compilation confirms the re-exported names still exist and remain visible at the expected paths.
- Diagnostic integration tests in consumers should import from `crate::diagnostics` to exercise this facade rather than private module paths.
