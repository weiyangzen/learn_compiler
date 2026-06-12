# Research: sources/rust/tests/ui/rfcs/rfc-1445-restrict-constants-in-patterns/allow-use-behind-cousin-variant.rs

## Purpose
- This Rust UI test focuses on structural-match restrictions for constants in patterns. It is expected to compile and run successfully, using a compact crate to pin compiler behavior for `allow-use-behind-cousin-variant.rs`.
- Source comments describe intent: rust-lang/rust#62614: we want to allow matching on constants of types that / have non-structural-match variants, *if* the constant itself does not use / any such variant..

## Important APIs/Data Structures
- Declared items include 1 struct, 2 fns, 1 enum, 4 consts: `struct Sum`, `fn eq`, `enum Eek`, `const THE_CONST`, `const SUM_THREE`, `const EEK_ZERO`, `const EEK_ONE`, `fn main`.
- Notable crate/item attributes: `#[derive(PartialEq, Eq)]`.

## Control Flow
- Execution or checking is rooted at `main`, which invokes the local test functions and/or constructs the values needed to trigger the compiler behavior.
- Key execution/checking paths cover match arms and pattern checking; runtime assertions/macros: `println!`.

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
- Runtime/check assertions or macros observed: `println!`.

## Source-Local Evidence
- Line count: 59; non-empty lines: 45.
- Item count by scan: 8; inline diagnostic count: 0; directive count: 1.
- Research scope was limited to this listed source file; no external stderr baselines or unrelated project files were consulted.
