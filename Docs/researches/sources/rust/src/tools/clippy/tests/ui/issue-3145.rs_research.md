# Research: sources/rust/src/tools/clippy/tests/ui/issue-3145.rs

## Purpose
This Clippy UI test fixture exercises a regression scenario captured by `issue-3145`. It is intentionally small and diagnostic-oriented: the file sets lint levels, constructs representative Rust code, and relies on compiletest annotations or stderr baselines to verify Clippy behavior.

## Important APIs/Data Structures
- Callable entry points and helpers include `main`.
- Notable macro calls include `println`, which are part of the syntactic surface the UI test feeds to Clippy.

## Control Flow
- `main` is the primary driver and sequences the lint-triggering expressions so compiletest can compare diagnostics at stable spans.

## Dependencies
- The fixture mostly depends on the Rust standard library plus the Clippy lint driver used by UI tests.

## Integration Points
- Integrated through Clippy compiletest UI infrastructure: the source file is compiled with the declared lint configuration and diagnostics are matched against expected output.
- Inline diagnostic markers are present (1 marker-bearing lines), making span stability part of the contract.

## Risks
- Small syntax changes can move spans and invalidate UI stderr expectations even when the lint logic is unchanged.
- Macro expansion and hygiene can hide the original span, so diagnostics must avoid suggesting edits in generated or ambiguous code.
- Because this is a regression fixture, removing odd-looking code may reintroduce the original bug it captures.

## Test/Build Signals
- Source size: 3 lines, 3 nonblank lines. This report was derived from the listed source file only.
- Primary build signal is successful compiletest execution with any expected diagnostics for this fixture.
- Inline annotations provide 1 local diagnostic expectations for stderr comparison.
