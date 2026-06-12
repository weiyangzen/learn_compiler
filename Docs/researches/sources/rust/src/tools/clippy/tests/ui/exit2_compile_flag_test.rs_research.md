# Research: sources/rust/src/tools/clippy/tests/ui/exit2_compile_flag_test.rs

## Purpose
This compile-flag companion fixture checks how the `exit` lint behaves when command-line lint levels are supplied by the test harness rather than only crate attributes.

## Important APIs/Data Structures
functions: `also_not_main`, `main`.

## Control Flow
`main` is the primary execution/compilation surface; it constructs small expressions that the lint pass visits during type checking and lint emission. Helper/test functions such as `also_not_main` isolate individual trigger shapes. Branching constructs provide type/context variation and ensure diagnostics are attached to the intended expression arms.

## Dependencies
`standard library APIs`. Lints explicitly involved include `exit`.

## Integration Points
Compiletest directives: `//@compile-flags: --test`. Lint configuration is declared through `warn(clippy::exit)`. Expected diagnostics are embedded with compiletest `//~` annotations (1 marker lines). It integrates with Clippy through the UI test harness, where the Rust source plus expected stderr/output files define the contract for lint behavior.

## Risks
Process-exit lint behavior depends on crate/test type and command-line lint levels, so companion compile-flag tests must stay aligned.

## Test/Build Signals
The strongest build signal is the presence of 1 expected diagnostic marker lines.

## Source Notes
The fixture has 15 source lines and 228 bytes. The report was derived only from the listed source file, treating compiletest comments and crate attributes as part of the source contract.
