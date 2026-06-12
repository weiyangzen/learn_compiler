# Research: sources/rust/tests/ui/lifetimes/issue-36744-without-calls.rs
## Purpose
This UI test targets lifetime name resolution, elision, higher-ranked binders, region inference, borrow checking, and lifetime diagnostics. The file comment notes: Tests for an LLVM abort when storing a lifetime-parametric fn into context that is expecting one that is not lifetime-parametric (i.e., has no `for <'_>`).

## Important APIs/Data Structures
Top-level declarations include struct `A`, struct `S`, fn `bad`, fn `main`.

Key declared items:
- `struct A`
- `struct S`
- `fn bad`
- `fn main`

## Control Flow
The test enters through `main`, constructing or referencing the declared items so the compiler must type-check, lay out, link, or diagnose them. The flow is through signature checking and borrow/region constraints; calls, assignments, returns, and trait obligations force the lifetime relationships.

## Dependencies
- No explicit `use`, `extern crate`, `aux-build`, or feature dependency was found in this source file.

## Integration Points
Runs under the Rust UI test harness from its source path; inline comments specify expected compile mode and diagnostics. Connects to lifetime name resolution, elision, HRTB handling, region solving, borrow checking, and diagnostic suggestions.

## Risks
- region-inference diagnostics are sensitive to borrow-checker recovery and suggestion ranking.

## Test/Build Signals
No explicit UI run directive is present; default UI compile-fail/check behavior is inferred by the harness and inline expectations. No inline `ERROR` markers were found in the listed source, suggesting a pass-style test or diagnostics captured externally by harness mode. The file uses Rust UI annotation comments, so span placement is part of the build signal.
