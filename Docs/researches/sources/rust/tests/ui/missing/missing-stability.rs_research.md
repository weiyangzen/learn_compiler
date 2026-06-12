# Research: sources/rust/tests/ui/missing/missing-stability.rs

## Purpose
This UI test exercises missing item/syntax diagnostics through `missing-stability`. The leading in-file note says: Checks that exported items without stability attributes cause an error. It is primarily expected diagnostic coverage, with the source itself serving as a compact regression case.

## Important APIs/Data Structures
- Primary Rust items declared here: `function unmarked`, `module foo`, `module bar`.
- Attributes visible in the source include `#![crate_type="lib"]`, `#![feature(staged_api)]`, `#[stable(feature = "stable_test_feature", since = "1.0.0")]`, `#[unstable(feature = "unstable_test_feature", issue = "none")]`, `#[unstable]`, `#[stable(feature = "stable_test_feature", since="1.0.0")]`, `#[stable]`.
- Size signal: 25 total line(s), 19 nonblank line(s), which keeps the regression focused on a narrow compiler surface.

## Control Flow
- Control flow is minimal; the test relies mainly on item declarations, type relationships, or single-expression bodies.
- No conventional `main` entry point is present; the file is intended as a library-style, auxiliary, parser, or missing-entry diagnostic case.
- Inline diagnostic markers attach expected compiler messages to specific statements or declarations.

## Dependencies
- Feature gates/unstable attributes: `#![feature(staged_api)]`.

## Integration Points
The test integrates with parser, resolver, and diagnostic recovery for incomplete programs. Its observable contract is the UI harness comparison against expected stderr diagnostics, shaped by the source annotations and any directives embedded at the top of the file.

## Risks
- Diagnostic text, span placement, or suggestion applicability can drift when type checking, borrow checking, parser recovery, or MIR diagnostics change.
- Unstable features or unsafe constructs are present, so validation may depend on nightly-only language behavior.

## Test/Build Signals
- No explicit harness directives were found; default UI compile behavior applies.
- Expected diagnostic annotations found: 1 distinct annotation(s). Representative annotations: `ERROR function has missing stability attribute`.
- Report generated from the listed source file only; no checklist state or unrelated project files were used.
