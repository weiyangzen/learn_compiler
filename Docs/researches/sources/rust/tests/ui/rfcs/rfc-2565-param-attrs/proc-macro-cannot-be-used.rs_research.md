# Research: sources/rust/tests/ui/rfcs/rfc-2565-param-attrs/proc-macro-cannot-be-used.rs

## Purpose
- This Rust UI test focuses on attributes on function parameters. It is contains inline expected diagnostics, using a compact crate to pin compiler behavior for `proc-macro-cannot-be-used.rs`.

## Important APIs/Data Structures
- Declared items include 1 struct, 13 fns, 1 type, 1 trait: `struct W`, `fn cvar`, `type Alias`, `fn free`, `fn inherent1`, `fn inherent2`, `fn inherent3`, `fn inherent4`, `fn issue_64682_associated_fn`, `trait A`, `fn trait1`, `fn trait2`, ... plus 4 more.
- Notable crate/item attributes: `#![feature(c_variadic)]`, `#![allow(anonymous_parameters)]`.
- Diagnostic-bearing constructs are marked by inline `//~` annotations such as `^ ERROR expected non-macro attribute, found attribute macro`, `| ERROR expected non-macro attribute, found attribute macro`.

## Control Flow
- Execution or checking is rooted at `main`, which invokes the local test functions and/or constructs the values needed to trigger the compiler behavior.
- Key execution/checking paths cover unsafe function or ABI boundaries.
- Inline `//~` annotations identify the exact statements or items expected to produce diagnostics, so control-flow changes can affect stderr normalization.

## Dependencies
- External crates imported in the test crate: `ident_mac`.
- Rust paths pulled into scope: `ident_mac::id`.
- Feature gates/unstable switches: `c_variadic`.

## Integration Points
- Integrated through Rust's UI compiletest suite at its source path; the harness interprets `//@` directives and inline `//~` annotations directly from this file.
- Harness directives present: `edition:2015`; `proc-macro: ident-mac.rs`.
- Expected diagnostics are embedded inline rather than inferred from external documentation; stderr baselines must stay aligned with these annotations.

## Risks
- Diagnostic wording, span placement, and suggestion applicability are brittle because the test asserts specific compiler errors or notes in source annotations.
- Feature-gated syntax can change parser, lowering, or type-check paths; removing or stabilizing a feature gate may require revisiting this test.
- ABI/linkage details are platform-sensitive; compiletest revisions or target filters must guard unsupported configurations.

## Test/Build Signals
- Compiletest directives: `edition:2015`; `proc-macro: ident-mac.rs`.
- Inline diagnostic annotations: 2 total (2 error-oriented, 0 warning-oriented, 0 note/help-oriented by text scan).

## Source-Local Evidence
- Line count: 67; non-empty lines: 57.
- Item count by scan: 16; inline diagnostic count: 2; directive count: 2.
- Research scope was limited to this listed source file; no external stderr baselines or unrelated project files were consulted.
