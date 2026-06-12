# Research: sources/rust/tests/ui/rfcs/rfc-2005-default-binding-mode/constref.rs

## Purpose
- This Rust UI test focuses on match ergonomics and default binding mode behavior. It is expected to compile and run successfully, using a compact crate to pin compiler behavior for `constref.rs`.
- Source comments describe intent: Check that (associated and free) const references are not mistaken for a / non-reference pattern (in which case they would be auto-dereferenced, making / the types mismatched)..

## Important APIs/Data Structures
- Declared items include 6 consts, 1 trait, 3 fns: `const CONST_REF`, `trait Foo`, `const CONST_REF_DEFAULT`, `const CONST_REF`, `const CONST_REF`, `const CONST_REF_DEFAULT`, `const CONST_REF`, `fn const_ref`, `fn associated_const_ref`, `fn main`.

## Control Flow
- Execution or checking is rooted at `main`, which invokes the local test functions and/or constructs the values needed to trigger the compiler behavior.
- Key execution/checking paths cover match arms and pattern checking; runtime assertions/macros: `assert!`.

## Dependencies
- The file depends primarily on the Rust standard prelude and compiletest harness directives in its own source.

## Integration Points
- Integrated through Rust's UI compiletest suite at its source path; the harness interprets `//@` directives and inline `//~` annotations directly from this file.
- Harness directives present: `run-pass`.

## Risks
- Runtime assertions or drop-order checks can become flaky only if evaluation order, optimization, or panic location behavior changes.

## Test/Build Signals
- Compiletest directives: `run-pass`.
- No inline `//~` diagnostics were found; success is judged by compile/run mode and assertions.
- Runtime/check assertions or macros observed: `assert!`.

## Source-Local Evidence
- Line count: 40; non-empty lines: 33.
- Item count by scan: 10; inline diagnostic count: 0; directive count: 1.
- Research scope was limited to this listed source file; no external stderr baselines or unrelated project files were consulted.
