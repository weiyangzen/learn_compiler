# Research: sources/rust/tests/ui/nll/closure-requirements/propagate-approximated-shorter-to-static-comparing-against-free.rs

## Purpose
This UI test exercises non-lexical lifetime borrow checking through `propagate-approximated-shorter-to-static-comparing-against-free`. The leading in-file note says: Test a case where we setup relationships like ''x: 'a' or ''a: 'x',. It is primarily expected diagnostic coverage, with the source itself serving as a compact regression case.

## Important APIs/Data Structures
- Primary Rust items declared here: `function foo`, `function case1`, `function case2`, `function main`, `type alias but`.
- Attributes visible in the source include `#![feature(rustc_attrs)]`, `#[rustc_regions]`.
- Imported APIs/crates include `std::cell::Cell`.
- Notable language/library signals include where clauses, higher-ranked trait bounds.
- Size signal: 41 total line(s), 32 nonblank line(s), which keeps the regression focused on a narrow compiler surface.

## Control Flow
- Control flow is minimal; the test relies mainly on item declarations, type relationships, or single-expression bodies.
- `main` is present and acts as the executable or compile-check entry point for the UI harness.
- Inline diagnostic markers attach expected compiler messages to specific statements or declarations.

## Dependencies
- Imports/crates referenced in source: `std::cell::Cell`.
- Compiler option dependencies: `compile-flags:-Zverbose-internals`.
- Feature gates/unstable attributes: `#![feature(rustc_attrs)]`.

## Integration Points
The test integrates with NLL region inference, closure region requirements, and borrow check reporting. Its observable contract is the UI harness comparison against expected stderr diagnostics, shaped by the source annotations and any directives embedded at the top of the file.

## Risks
- Diagnostic text, span placement, or suggestion applicability can drift when type checking, borrow checking, parser recovery, or MIR diagnostics change.
- Custom compiler flags make the test sensitive to phase ordering and option-specific behavior.
- Unstable features or unsafe constructs are present, so validation may depend on nightly-only language behavior.

## Test/Build Signals
- Harness directives present: `compile-flags:-Zverbose-internals`.
- Expected diagnostic annotations found: 2 distinct annotation(s). Representative annotations: `ERROR`; `ERROR 'a' does not live long enough`.
- Report generated from the listed source file only; no checklist state or unrelated project files were used.
