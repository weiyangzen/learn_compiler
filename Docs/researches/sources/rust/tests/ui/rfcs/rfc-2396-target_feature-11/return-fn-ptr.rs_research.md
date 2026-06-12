# Research: sources/rust/tests/ui/rfcs/rfc-2396-target_feature-11/return-fn-ptr.rs

## Purpose
- This Rust UI test focuses on target_feature attributes, safety, and function pointer interactions. It is expected to compile and run successfully, using a compact crate to pin compiler behavior for `return-fn-ptr.rs`.

## Important APIs/Data Structures
- Declared items include 3 fns: `fn foo`, `fn bar`, `fn main`.
- Notable crate/item attributes: `#[target_feature(enable = "sse2")]`.

## Control Flow
- Execution or checking is rooted at `main`, which invokes the local test functions and/or constructs the values needed to trigger the compiler behavior.
- Key execution/checking paths cover explicit return expressions; unsafe function or ABI boundaries; runtime assertions/macros: `assert!`.

## Dependencies
- Feature gates/unstable switches: `enable = "sse2"`.

## Integration Points
- Integrated through Rust's UI compiletest suite at its source path; the harness interprets `//@` directives and inline `//~` annotations directly from this file.
- Harness directives present: `only-x86_64`; `run-pass`.

## Risks
- Feature-gated syntax can change parser, lowering, or type-check paths; removing or stabilizing a feature gate may require revisiting this test.
- Runtime assertions or drop-order checks can become flaky only if evaluation order, optimization, or panic location behavior changes.

## Test/Build Signals
- Compiletest directives: `only-x86_64`; `run-pass`.
- No inline `//~` diagnostics were found; success is judged by compile/run mode and assertions.
- Runtime/check assertions or macros observed: `assert!`.

## Source-Local Evidence
- Line count: 20; non-empty lines: 17.
- Item count by scan: 3; inline diagnostic count: 0; directive count: 2.
- Research scope was limited to this listed source file; no external stderr baselines or unrelated project files were consulted.
