# Research: sources/rust/tests/ui/nll/decl-macro-illegal-copy.rs

## Purpose
This UI test exercises non-lexical lifetime borrow checking through `decl-macro-illegal-copy`. The leading in-file note says: Regression test for #46314. It is primarily expected diagnostic coverage, with the source itself serving as a compact regression case.

## Important APIs/Data Structures
- Primary Rust items declared here: `function main`, `function assert_two_non_copy`, `struct NonCopy`, `struct Wrapper`.
- Attributes visible in the source include `#![feature(decl_macro)]`.
- Notable language/library signals include equality assertions, String values.
- Size signal: 29 total line(s), 22 nonblank line(s), which keeps the regression focused on a narrow compiler surface.

## Control Flow
- Control-flow constructs present include for loops.
- `main` is present and acts as the executable or compile-check entry point for the UI harness.
- Inline diagnostic markers attach expected compiler messages to specific statements or declarations.

## Dependencies
- Feature gates/unstable attributes: `#![feature(decl_macro)]`.

## Integration Points
The test integrates with NLL region inference, closure region requirements, and borrow check reporting. Its observable contract is the UI harness comparison against expected stderr diagnostics, shaped by the source annotations and any directives embedded at the top of the file.

## Risks
- Diagnostic text, span placement, or suggestion applicability can drift when type checking, borrow checking, parser recovery, or MIR diagnostics change.
- Unstable features or unsafe constructs are present, so validation may depend on nightly-only language behavior.

## Test/Build Signals
- No explicit harness directives were found; default UI compile behavior applies.
- Expected diagnostic annotations found: 1 distinct annotation(s). Representative annotations: `ERROR use of moved value: 'wrapper.inner' [E0382]`.
- Report generated from the listed source file only; no checklist state or unrelated project files were used.
