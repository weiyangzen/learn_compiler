# Research: sources/rust/tests/ui/mismatched_types/hr-projection-mismatch.rs

## Purpose
This UI test exercises type mismatch diagnostics and suggestions through `hr-projection-mismatch`. The leading in-file note says: Regression test for <https://github.com/rust-lang/rust/issues/141322>.. It is primarily expected diagnostic coverage, with the source itself serving as a compact regression case.

## Important APIs/Data Structures
- Primary Rust items declared here: `function wrap`, `function foo`, `function main`, `struct Thing`, `trait Trait`, `type alias Assoc`, `type alias mismatch`, `impl Trait<'a> for Thing`.
- Notable language/library signals include higher-ranked trait bounds.
- Size signal: 26 total line(s), 18 nonblank line(s), which keeps the regression focused on a narrow compiler surface.

## Control Flow
- Control-flow constructs present include match expressions, for loops.
- `main` is present and acts as the executable or compile-check entry point for the UI harness.
- Inline diagnostic markers attach expected compiler messages to specific statements or declarations.

## Dependencies
- The file is self-contained apart from the standard/core library items implied by the Rust code and the UI test harness.

## Integration Points
The test integrates with type checker expectation handling and diagnostic suggestion machinery. Its observable contract is the UI harness comparison against expected stderr diagnostics, shaped by the source annotations and any directives embedded at the top of the file.

## Risks
- Diagnostic text, span placement, or suggestion applicability can drift when type checking, borrow checking, parser recovery, or MIR diagnostics change.
- Custom compiler flags make the test sensitive to phase ordering and option-specific behavior.

## Test/Build Signals
- Harness directives present: `revisions: current next`; `ignore-compare-mode-next-solver (explicit revisions)`; `[next] compile-flags: -Znext-solver`.
- Expected diagnostic annotations found: 2 distinct annotation(s). Representative annotations: `[next]~^ ERROR type mismatch resolving '<Thing as Trait<'a>>::Assoc == &i32`; `[current]~^^ ERROR mismatched types`.
- Report generated from the listed source file only; no checklist state or unrelated project files were used.
