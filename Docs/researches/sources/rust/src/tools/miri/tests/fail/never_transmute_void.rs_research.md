# Research: sources/rust/src/tools/miri/tests/fail/never_transmute_void.rs

## Purpose
This failing test exercises a focused Miri regression case. Source comments describe: This should fail even without validation. The expected diagnostic centers on entering unreachable code. Key exercised mechanisms include unsafe, and transmute.

## Important APIs/data structures
Declared items: `fn f(v: Void) -> !`, `fn main()`, `type VoidI`, and `type Void`. Important exercised APIs/constructs: `unsafe`, and `transmute`.

## Control flow
Execution enters `main` and drives the smallest sequence needed to reach the annotated behavior. Notable calls/macros in that path include `f`, and `m::f`. Unsafe blocks or declarations are part of the control path, which is expected for a Miri UB/regression fixture. The `//~ ERROR` annotation marks the operation where the harness expects interpretation to stop.

## Dependencies
Imports/modules: none beyond the Rust prelude and items declared in the file. Crate/item attributes include `feature(never_type)`, and `allow(unused, invalid_value)`. Semantic dependencies include `unsafe`, and `transmute`.

## Integration points
Miri compiletest fail harness and stderr pattern matching, and inline `//~ ERROR` annotations that bind source locations to diagnostics.

## Risks
The fixture is a narrow regression test, so its value depends on preserving the exact harness expectation. The reportable failure is tied to the annotated diagnostic text; wording churn can require blessed-output updates even when behavior remains correct. Because the test intentionally uses low-level operations, simplification by the compiler or library changes can hide the intended invalid access.

## Test/build signals
Expected signal: Miri should reject this test and match the inline diagnostic annotations. Annotated failures include `ERROR: entering unreachable code`. No extra compiletest directives are present, so default Miri test configuration is the main build signal.
