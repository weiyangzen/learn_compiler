# Research: sources/rust/tests/ui/rfcs/rfc-1717-dllimport/multiple-renames.rs

## Purpose
- This Rust UI test focuses on native library import modifiers and rename diagnostics. It is contains inline expected diagnostics, using a compact crate to pin compiler behavior for `multiple-renames.rs`.

## Important APIs/Data Structures
- No public API surface is exported; the file is a self-contained compiler test crate.
- Notable crate/item attributes: `#![crate_type = "lib"]`, `#[link(name = "foo")]`.
- Diagnostic-bearing constructs are marked by inline `//~` annotations such as `? ERROR multiple renamings were specified for library `foo``.

## Control Flow
- Control flow is mostly declarative: item definitions, constants, attributes, or patterns are enough for the compiler pass under test to run.
- Inline `//~` annotations identify the exact statements or items expected to produce diagnostics, so control-flow changes can affect stderr normalization.

## Dependencies
- Harness compile flags: `-l foo:bar -l foo:baz`.

## Integration Points
- Integrated through Rust's UI compiletest suite at its source path; the harness interprets `//@` directives and inline `//~` annotations directly from this file.
- Harness directives present: `compile-flags: -l foo:bar -l foo:baz`.
- Expected diagnostics are embedded inline rather than inferred from external documentation; stderr baselines must stay aligned with these annotations.

## Risks
- Diagnostic wording, span placement, and suggestion applicability are brittle because the test asserts specific compiler errors or notes in source annotations.
- ABI/linkage details are platform-sensitive; compiletest revisions or target filters must guard unsupported configurations.

## Test/Build Signals
- Compiletest directives: `compile-flags: -l foo:bar -l foo:baz`.
- Inline diagnostic annotations: 1 total (1 error-oriented, 0 warning-oriented, 0 note/help-oriented by text scan).

## Source-Local Evidence
- Line count: 8; non-empty lines: 5.
- Item count by scan: 0; inline diagnostic count: 1; directive count: 1.
- Research scope was limited to this listed source file; no external stderr baselines or unrelated project files were consulted.
