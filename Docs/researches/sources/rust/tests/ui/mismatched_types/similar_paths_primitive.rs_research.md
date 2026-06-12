# Research: sources/rust/tests/ui/mismatched_types/similar_paths_primitive.rs

## Purpose
This UI test exercises type mismatch diagnostics and suggestions through `similar_paths_primitive`. It is primarily expected diagnostic coverage, using a small Rust program to lock down compiler output or absence of regressions.

## Important APIs/Data Structures
- Primary Rust items declared here: `function foo`, `function bar`, `function main`, `struct bool`, `struct str`.
- Attributes visible in the source include `#![allow(non_camel_case_types)]`.
- Size signal: 23 total line(s), 19 nonblank line(s), which keeps the regression focused on a narrow compiler surface.

## Control Flow
- Control-flow constructs present include match expressions.
- `main` is present and acts as the executable or compile-check entry point for the UI harness.
- Inline diagnostic markers attach expected compiler messages to specific statements or declarations.

## Dependencies
- The file is self-contained apart from the standard/core library items implied by the Rust code and the UI test harness.

## Integration Points
The test integrates with type checker expectation handling and diagnostic suggestion machinery. Its observable contract is the UI harness comparison against expected stderr diagnostics, shaped by the source annotations and any directives embedded at the top of the file.

## Risks
- Diagnostic text, span placement, or suggestion applicability can drift when type checking, borrow checking, parser recovery, or MIR diagnostics change.

## Test/Build Signals
- No explicit harness directives were found; default UI compile behavior applies.
- Expected diagnostic annotations found: 11 distinct annotation(s). Representative annotations: `NOTE the other 'bool' is defined in the current crate`; `NOTE the other 'str' is defined in the current crate`; `NOTE function defined here`; `ERROR mismatched types [E0308]`; `NOTE expected 'bool', found a different 'bool'`; ...
- Report generated from the listed source file only; no checklist state or unrelated project files were used.
