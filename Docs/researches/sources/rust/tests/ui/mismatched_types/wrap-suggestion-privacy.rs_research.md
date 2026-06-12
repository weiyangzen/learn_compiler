# Research: sources/rust/tests/ui/mismatched_types/wrap-suggestion-privacy.rs

## Purpose
This UI test exercises type mismatch diagnostics and suggestions through `wrap-suggestion-privacy`. The leading in-file note says: Suggest wrapping expression because type is local. It is primarily expected diagnostic coverage, with the source itself serving as a compact regression case.

## Important APIs/Data Structures
- Primary Rust items declared here: `function needs_wrapper`, `function needs_wrapping`, `function needs_ready`, `function main`, `struct Wrapper`, `type alias is`, `module inner`.
- Size signal: 25 total line(s), 20 nonblank line(s), which keeps the regression focused on a narrow compiler surface.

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
- Expected diagnostic annotations found: 3 distinct annotation(s). Representative annotations: `ERROR mismatched types`; `HELP try wrapping the expression in 'inner::Wrapper'`; `HELP try wrapping the expression in 'std::num::Wrapping'`.
- Report generated from the listed source file only; no checklist state or unrelated project files were used.
