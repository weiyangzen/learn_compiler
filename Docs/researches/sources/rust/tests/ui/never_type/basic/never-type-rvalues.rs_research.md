# Research: sources/rust/tests/ui/never_type/basic/never-type-rvalues.rs

## Purpose
This UI test exercises never type checking, fallback, and diagnostics through `never-type-rvalues`. The leading in-file note says: Check that the never type can be used in various positions.. It is primarily compile-pass coverage, with the source itself serving as a compact regression case.

## Important APIs/Data Structures
- Primary Rust items declared here: `function never_direct`, `function never_ref_pat`, `function never_ref`, `function never_pointer`, `function never_slice`, `function never_match`, `function main`, `type alias can`.
- Attributes visible in the source include `#![feature(never_type)]`, `#![allow(dead_code)]`, `#![allow(path_statements)]`, `#![allow(unreachable_patterns)]`.
- Notable language/library signals include Result types.
- Size signal: 41 total line(s), 32 nonblank line(s), which keeps the regression focused on a narrow compiler surface.

## Control Flow
- Control-flow constructs present include match expressions, unsafe blocks or items.
- `main` is present and acts as the executable or compile-check entry point for the UI harness.
- The absence of inline error markers means the important flow signal is successful compilation, running, or stable MIR/debug output generation.

## Dependencies
- Feature gates/unstable attributes: `#![feature(never_type)]`.

## Integration Points
The test integrates with never type fallback, coercions, pattern exhaustiveness, and edition/lint behavior. Its observable contract is the UI harness comparison against pass/build output expectations, shaped by the source annotations and any directives embedded at the top of the file.

## Risks
- Because this is a pass/build-style regression, the main risk is an internal compiler error, changed MIR/codegen behavior, or an accidentally introduced diagnostic.
- Unstable features or unsafe constructs are present, so validation may depend on nightly-only language behavior.

## Test/Build Signals
- Harness directives present: `run-pass`.
- No inline diagnostic annotations were found, so success is inferred from compile/run/build directives or default pass expectations.
- Report generated from the listed source file only; no checklist state or unrelated project files were used.
