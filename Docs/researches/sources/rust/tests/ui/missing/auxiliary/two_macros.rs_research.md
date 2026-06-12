# Research: sources/rust/tests/ui/missing/auxiliary/two_macros.rs

## Purpose
This UI test exercises missing item/syntax diagnostics through `two_macros`. It is primarily compiler behavior coverage, using a small Rust program to lock down compiler output or absence of regressions.

## Important APIs/Data Structures
- Primary Rust items declared here: `macro macro_one`, `macro macro_two`.
- Attributes visible in the source include `#[macro_export]`.
- Size signal: 6 total line(s), 4 nonblank line(s), which keeps the regression focused on a narrow compiler surface.

## Control Flow
- Control flow is minimal; the test relies mainly on item declarations, type relationships, or single-expression bodies.
- No conventional `main` entry point is present; the file is intended as a library-style, auxiliary, parser, or missing-entry diagnostic case.
- The absence of inline error markers means the important flow signal is successful compilation, running, or stable MIR/debug output generation.

## Dependencies
- The file is self-contained apart from the standard/core library items implied by the Rust code and the UI test harness.

## Integration Points
The test integrates with parser, resolver, and diagnostic recovery for incomplete programs. Its observable contract is the UI harness comparison against pass/build output expectations, shaped by the source annotations and any directives embedded at the top of the file.

## Risks
- Because this is a pass/build-style regression, the main risk is an internal compiler error, changed MIR/codegen behavior, or an accidentally introduced diagnostic.

## Test/Build Signals
- No explicit harness directives were found; default UI compile behavior applies.
- No inline diagnostic annotations were found, so success is inferred from compile/run/build directives or default pass expectations.
- Report generated from the listed source file only; no checklist state or unrelated project files were used.
