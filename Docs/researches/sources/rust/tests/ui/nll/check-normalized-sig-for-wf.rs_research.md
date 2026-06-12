# Research: sources/rust/tests/ui/nll/check-normalized-sig-for-wf.rs

## Purpose
This UI test exercises non-lexical lifetime borrow checking through `check-normalized-sig-for-wf`. The leading in-file note says: <https://github.com/rust-lang/rust/issues/114936>. It is primarily expected diagnostic coverage, with the source itself serving as a compact regression case.

## Important APIs/Data Structures
- Primary Rust items declared here: `function whoops`, `function extend`, `function extend_mut`, `function main`, `struct Bounded`, `static str`, `static T`.
- Notable language/library signals include String values, Box pointers, trait objects, higher-ranked trait bounds.
- Size signal: 32 total line(s), 27 nonblank line(s), which keeps the regression focused on a narrow compiler surface.

## Control Flow
- Control flow is minimal; the test relies mainly on item declarations, type relationships, or single-expression bodies.
- `main` is present and acts as the executable or compile-check entry point for the UI harness.
- Inline diagnostic markers attach expected compiler messages to specific statements or declarations.

## Dependencies
- The file is self-contained apart from the standard/core library items implied by the Rust code and the UI test harness.

## Integration Points
The test integrates with NLL region inference, closure region requirements, and borrow check reporting. Its observable contract is the UI harness comparison against expected stderr diagnostics, shaped by the source annotations and any directives embedded at the top of the file.

## Risks
- Diagnostic text, span placement, or suggestion applicability can drift when type checking, borrow checking, parser recovery, or MIR diagnostics change.
- Custom compiler flags make the test sensitive to phase ordering and option-specific behavior.

## Test/Build Signals
- Harness directives present: `revisions: current next`; `ignore-compare-mode-next-solver (explicit revisions)`; `[next] compile-flags: -Znext-solver`.
- Expected diagnostic annotations found: 2 distinct annotation(s). Representative annotations: `ERROR 's' does not live long enough`; `ERROR borrowed data escapes outside of function`.
- Report generated from the listed source file only; no checklist state or unrelated project files were used.
