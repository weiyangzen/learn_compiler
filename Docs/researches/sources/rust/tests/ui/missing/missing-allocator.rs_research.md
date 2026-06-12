# Research: sources/rust/tests/ui/missing/missing-allocator.rs

## Purpose
This UI test exercises missing item/syntax diagnostics through `missing-allocator`. It is primarily expected diagnostic coverage, using a small Rust program to lock down compiler output or absence of regressions.

## Important APIs/Data Structures
- Primary Rust items declared here: `function panic`, `function oom`.
- Attributes visible in the source include `#![no_std]`, `#![crate_type = "staticlib"]`, `#![feature(alloc_error_handler)]`, `#[panic_handler]`, `#[alloc_error_handler]`.
- Imported APIs/crates include `alloc`.
- Size signal: 21 total line(s), 15 nonblank line(s), which keeps the regression focused on a narrow compiler surface.

## Control Flow
- Control-flow constructs present include loop expressions, question-mark propagation.
- No conventional `main` entry point is present; the file is intended as a library-style, auxiliary, parser, or missing-entry diagnostic case.
- Inline diagnostic markers attach expected compiler messages to specific statements or declarations.

## Dependencies
- Imports/crates referenced in source: `alloc`.
- Compiler option dependencies: `compile-flags: -C panic=abort`.
- Feature gates/unstable attributes: `#![feature(alloc_error_handler)]`.

## Integration Points
The test integrates with parser, resolver, and diagnostic recovery for incomplete programs. Its observable contract is the UI harness comparison against expected stderr diagnostics, shaped by the source annotations and any directives embedded at the top of the file.

## Risks
- Diagnostic text, span placement, or suggestion applicability can drift when type checking, borrow checking, parser recovery, or MIR diagnostics change.
- Custom compiler flags make the test sensitive to phase ordering and option-specific behavior.
- Unstable features or unsafe constructs are present, so validation may depend on nightly-only language behavior.

## Test/Build Signals
- Harness directives present: `compile-flags: -C panic=abort`; `no-prefer-dynamic`.
- Expected diagnostic annotations found: 1 distinct annotation(s). Representative annotations: `? ERROR no global memory allocator found but one is required`.
- Report generated from the listed source file only; no checklist state or unrelated project files were used.
