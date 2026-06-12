# Research: sources/rust/tests/ui/nll/closure-requirements/propagate-multiple-requirements.rs

## Purpose
This UI test exercises non-lexical lifetime borrow checking through `propagate-multiple-requirements`. The leading in-file note says: Test that we propagate *all* requirements to the caller, not just the first. It is primarily expected diagnostic coverage, with the source itself serving as a compact regression case.

## Important APIs/Data Structures
- Primary Rust items declared here: `function once`, `function dangle`, `function main`.
- Notable language/library signals include printing.
- Size signal: 24 total line(s), 20 nonblank line(s), which keeps the regression focused on a narrow compiler surface.

## Control Flow
- Control-flow constructs present include question-mark propagation.
- `main` is present and acts as the executable or compile-check entry point for the UI harness.
- Inline diagnostic markers attach expected compiler messages to specific statements or declarations.

## Dependencies
- The file is self-contained apart from the standard/core library items implied by the Rust code and the UI test harness.

## Integration Points
The test integrates with NLL region inference, closure region requirements, and borrow check reporting. Its observable contract is the UI harness comparison against expected stderr diagnostics, shaped by the source annotations and any directives embedded at the top of the file.

## Risks
- Diagnostic text, span placement, or suggestion applicability can drift when type checking, borrow checking, parser recovery, or MIR diagnostics change.

## Test/Build Signals
- No explicit harness directives were found; default UI compile behavior applies.
- Expected diagnostic annotations found: 1 distinct annotation(s). Representative annotations: `ERROR`.
- Report generated from the listed source file only; no checklist state or unrelated project files were used.
