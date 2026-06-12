# Research: sources/rust/tests/ui/rfcs/rfc-2396-target_feature-11/issue-108655-inline-always-closure.rs

## Purpose
- This Rust UI test focuses on target_feature attributes, safety, and function pointer interactions. It is expected to type-check successfully, using a compact crate to pin compiler behavior for `issue-108655-inline-always-closure.rs`.
- Source comments describe intent: Tests #108655: closures in `#[target_feature]` functions can still be marked #[inline(always)].

## Important APIs/Data Structures
- Declared items include 2 fns: `fn test`, `fn main`.
- Notable crate/item attributes: `#[target_feature(enable = "avx")]`, `#[inline(always)]`.

## Control Flow
- Execution or checking is rooted at `main`, which invokes the local test functions and/or constructs the values needed to trigger the compiler behavior.
- Key execution/checking paths cover unsafe function or ABI boundaries.

## Dependencies
- Feature gates/unstable switches: `enable = "avx"`.

## Integration Points
- Integrated through Rust's UI compiletest suite at its source path; the harness interprets `//@` directives and inline `//~` annotations directly from this file.
- Harness directives present: `check-pass`; `only-x86_64`.

## Risks
- Feature-gated syntax can change parser, lowering, or type-check paths; removing or stabilizing a feature gate may require revisiting this test.

## Test/Build Signals
- Compiletest directives: `check-pass`; `only-x86_64`.
- No inline `//~` diagnostics were found; success is judged by compile/run mode and assertions.

## Source-Local Evidence
- Line count: 14; non-empty lines: 11.
- Item count by scan: 2; inline diagnostic count: 0; directive count: 2.
- Research scope was limited to this listed source file; no external stderr baselines or unrelated project files were consulted.
