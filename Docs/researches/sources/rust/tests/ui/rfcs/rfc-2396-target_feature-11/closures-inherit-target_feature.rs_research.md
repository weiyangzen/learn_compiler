# Research: sources/rust/tests/ui/rfcs/rfc-2396-target_feature-11/closures-inherit-target_feature.rs

## Purpose
- This Rust UI test focuses on target_feature attributes, safety, and function pointer interactions. It is expected to type-check successfully, using a compact crate to pin compiler behavior for `closures-inherit-target_feature.rs`.
- Source comments describe intent: Tests #73631: closures inherit `#[target_feature]` annotations.

## Important APIs/Data Structures
- Declared items include 3 fns: `fn also_use_avx`, `fn use_avx`, `fn main`.
- Notable crate/item attributes: `#[target_feature(enable = "avx")]`.

## Control Flow
- Execution or checking is rooted at `main`, which invokes the local test functions and/or constructs the values needed to trigger the compiler behavior.
- Key execution/checking paths cover runtime assertions/macros: `println!`.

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
- Runtime/check assertions or macros observed: `println!`.

## Source-Local Evidence
- Line count: 16; non-empty lines: 12.
- Item count by scan: 3; inline diagnostic count: 0; directive count: 2.
- Research scope was limited to this listed source file; no external stderr baselines or unrelated project files were consulted.
