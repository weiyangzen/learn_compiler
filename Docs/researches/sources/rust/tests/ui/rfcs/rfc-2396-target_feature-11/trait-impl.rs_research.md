# Research: sources/rust/tests/ui/rfcs/rfc-2396-target_feature-11/trait-impl.rs

## Purpose
- This Rust UI test focuses on target_feature attributes, safety, and function pointer interactions. It is contains inline expected diagnostics, using a compact crate to pin compiler behavior for `trait-impl.rs`.

## Important APIs/Data Structures
- Declared items include 2 traits, 6 fns, 1 struct: `trait Foo`, `fn foo`, `fn unsf_foo`, `struct Bar`, `fn foo`, `fn unsf_foo`, `trait Qux`, `fn foo`, `fn main`.
- Notable crate/item attributes: `#[target_feature(enable = "sse2")]`.
- Diagnostic-bearing constructs are marked by inline `//~` annotations such as `^ ERROR cannot be applied to safe trait method`, `^ ERROR method `foo` has an incompatible type for trait`.

## Control Flow
- Execution or checking is rooted at `main`, which invokes the local test functions and/or constructs the values needed to trigger the compiler behavior.
- Key execution/checking paths cover unsafe function or ABI boundaries.
- Inline `//~` annotations identify the exact statements or items expected to produce diagnostics, so control-flow changes can affect stderr normalization.

## Dependencies
- Feature gates/unstable switches: `enable = "sse2"`.

## Integration Points
- Integrated through Rust's UI compiletest suite at its source path; the harness interprets `//@` directives and inline `//~` annotations directly from this file.
- Harness directives present: `only-x86_64`.
- Expected diagnostics are embedded inline rather than inferred from external documentation; stderr baselines must stay aligned with these annotations.

## Risks
- Diagnostic wording, span placement, and suggestion applicability are brittle because the test asserts specific compiler errors or notes in source annotations.
- Feature-gated syntax can change parser, lowering, or type-check paths; removing or stabilizing a feature gate may require revisiting this test.

## Test/Build Signals
- Compiletest directives: `only-x86_64`.
- Inline diagnostic annotations: 2 total (2 error-oriented, 0 warning-oriented, 0 note/help-oriented by text scan).

## Source-Local Evidence
- Line count: 26; non-empty lines: 20.
- Item count by scan: 9; inline diagnostic count: 2; directive count: 1.
- Research scope was limited to this listed source file; no external stderr baselines or unrelated project files were consulted.
