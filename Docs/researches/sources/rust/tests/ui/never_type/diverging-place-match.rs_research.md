# Research: sources/rust/tests/ui/never_type/diverging-place-match.rs

## Purpose
This UI test exercises never type checking, fallback, and diagnostics through `diverging-place-match`. The leading in-file note says: Since '*x' "diverges" in HIR, but doesn't count as a read in MIR, this. It is primarily expected diagnostic coverage, with the source itself serving as a compact regression case.

## Important APIs/Data Structures
- Primary Rust items declared here: `function not_a_read`, `function not_a_read_implicit`, `function not_a_read_guide_coercion`, `function empty_match`, `function field_projection`, `function covered_arm`, `function uncovered_arm`, `function coerce_ref_binding`, `function main`.
- Attributes visible in the source include `#![feature(never_type)]`.
- Size signal: 75 total line(s), 65 nonblank line(s), which keeps the regression focused on a narrow compiler surface.

## Control Flow
- Control-flow constructs present include match expressions, conditional branches, unsafe blocks or items.
- `main` is present and acts as the executable or compile-check entry point for the UI harness.
- Inline diagnostic markers attach expected compiler messages to specific statements or declarations.

## Dependencies
- Feature gates/unstable attributes: `#![feature(never_type)]`.

## Integration Points
The test integrates with never type fallback, coercions, pattern exhaustiveness, and edition/lint behavior. Its observable contract is the UI harness comparison against expected stderr diagnostics, shaped by the source annotations and any directives embedded at the top of the file.

## Risks
- Diagnostic text, span placement, or suggestion applicability can drift when type checking, borrow checking, parser recovery, or MIR diagnostics change.
- Unstable features or unsafe constructs are present, so validation may depend on nightly-only language behavior.

## Test/Build Signals
- No explicit harness directives were found; default UI compile behavior applies.
- Expected diagnostic annotations found: 1 distinct annotation(s). Representative annotations: `ERROR mismatched types`.
- Report generated from the listed source file only; no checklist state or unrelated project files were used.
