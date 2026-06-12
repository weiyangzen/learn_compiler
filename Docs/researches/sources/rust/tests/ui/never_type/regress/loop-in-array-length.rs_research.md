# Research: sources/rust/tests/ui/never_type/regress/loop-in-array-length.rs

## Purpose
This UI test exercises never type checking, fallback, and diagnostics through `loop-in-array-length`. The leading in-file note says: Regression test for <https://github.com/rust-lang/rust/issues/52443>. It is primarily expected diagnostic coverage, with the source itself serving as a compact regression case.

## Important APIs/Data Structures
- Primary Rust items declared here: `function main`.
- Size signal: 15 total line(s), 10 nonblank line(s), which keeps the regression focused on a narrow compiler surface.

## Control Flow
- Control-flow constructs present include match expressions, while loops, loop expressions, for loops, breaks, continues.
- `main` is present and acts as the executable or compile-check entry point for the UI harness.
- Inline diagnostic markers attach expected compiler messages to specific statements or declarations.

## Dependencies
- The file is self-contained apart from the standard/core library items implied by the Rust code and the UI test harness.

## Integration Points
The test integrates with never type fallback, coercions, pattern exhaustiveness, and edition/lint behavior. Its observable contract is the UI harness comparison against expected stderr diagnostics, shaped by the source annotations and any directives embedded at the top of the file.

## Risks
- Diagnostic text, span placement, or suggestion applicability can drift when type checking, borrow checking, parser recovery, or MIR diagnostics change.

## Test/Build Signals
- No explicit harness directives were found; default UI compile behavior applies.
- Expected diagnostic annotations found: 3 distinct annotation(s). Representative annotations: `ERROR mismatched types`; `WARN denote infinite loops with`; `ERROR cannot use 'for'`.
- Report generated from the listed source file only; no checklist state or unrelated project files were used.
