# Research: sources/rust/tests/ui/nll/closure-requirements/thread_scope_correct_implied_bound.rs

## Purpose
This UI test exercises non-lexical lifetime borrow checking through `thread_scope_correct_implied_bound`. The leading in-file note says: This example broke while refactoring the way closure. It is primarily compile-pass coverage, with the source itself serving as a compact regression case.

## Important APIs/Data Structures
- Primary Rust items declared here: `function outlives_hr`, `function takes_closure_implied_bound`, `function requires_external_outlives_hr`, `function main`, `struct Outlives`, `impl Outlives<'hr, 'scope>`, `impl for<'hr> FnOnce(Outlives<'hr, 'scope>))`.
- Notable language/library signals include higher-ranked trait bounds.
- Size signal: 24 total line(s), 18 nonblank line(s), which keeps the regression focused on a narrow compiler surface.

## Control Flow
- Control-flow constructs present include match expressions, while loops.
- `main` is present and acts as the executable or compile-check entry point for the UI harness.
- The absence of inline error markers means the important flow signal is successful compilation, running, or stable MIR/debug output generation.

## Dependencies
- The file is self-contained apart from the standard/core library items implied by the Rust code and the UI test harness.

## Integration Points
The test integrates with NLL region inference, closure region requirements, and borrow check reporting. Its observable contract is the UI harness comparison against pass/build output expectations, shaped by the source annotations and any directives embedded at the top of the file.

## Risks
- Because this is a pass/build-style regression, the main risk is an internal compiler error, changed MIR/codegen behavior, or an accidentally introduced diagnostic.

## Test/Build Signals
- Harness directives present: `check-pass`.
- No inline diagnostic annotations were found, so success is inferred from compile/run/build directives or default pass expectations.
- Report generated from the listed source file only; no checklist state or unrelated project files were used.
