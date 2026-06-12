# Research: sources/rust/src/tools/miri/tests/fail/layout_cycle.rs

## Purpose
This failing test exercises a focused Miri regression case. The expected diagnostic centers on cycle detected when computing layout of.

## Important APIs/data structures
Declared items: `fn main()`, `type S`, and `type alias I`.

## Control flow
Execution enters `main` and drives the smallest sequence needed to reach the annotated behavior. Notable calls/macros in that path include `println`. The `//~ ERROR` annotation marks the operation where the harness expects interpretation to stop.

## Dependencies
Imports/modules: `use std::mem`.

## Integration points
Miri compiletest fail harness and stderr pattern matching, and inline `//~ ERROR` annotations that bind source locations to diagnostics.

## Risks
The fixture is a narrow regression test, so its value depends on preserving the exact harness expectation. The reportable failure is tied to the annotated diagnostic text; wording churn can require blessed-output updates even when behavior remains correct.

## Test/build signals
Expected signal: Miri should reject this test and match the inline diagnostic annotations. Annotated failures include `ERROR: cycle detected when computing layout of`. No extra compiletest directives are present, so default Miri test configuration is the main build signal.
