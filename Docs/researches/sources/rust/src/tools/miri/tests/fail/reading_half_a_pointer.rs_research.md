# Research: sources/rust/src/tools/miri/tests/fail/reading_half_a_pointer.rs

## Purpose
This failing test exercises a focused Miri regression case. Source comments describe: We use packed structs to get around alignment restrictions; But we need to guarantee some alignment. The expected diagnostic centers on is a dangling pointer (it has no provenance). Key exercised mechanisms include unsafe, ptr, repr, align, packed, and load.

## Important APIs/data structures
Declared items: `fn main()`, `type Data`, `type Wrapper`, and `static/const G`. Important exercised APIs/constructs: `unsafe`, `ptr`, `repr`, `align`, `packed`, and `load`.

## Control flow
Execution enters `main` and drives the smallest sequence needed to reach the annotated behavior. Notable calls/macros in that path include `repr`, `struct`, and `pointer`. Unsafe blocks or declarations are part of the control path, which is expected for a Miri UB/regression fixture. The `//~ ERROR` annotation marks the operation where the harness expects interpretation to stop.

## Dependencies
Imports/modules: none beyond the Rust prelude and items declared in the file. Crate/item attributes include `allow(dead_code)`, and `repr(C, packed)`. Semantic dependencies include `unsafe`, `ptr`, `repr`, `align`, `packed`, and `load`.

## Integration points
Miri compiletest fail harness and stderr pattern matching, and inline `//~ ERROR` annotations that bind source locations to diagnostics.

## Risks
The fixture is a narrow regression test, so its value depends on preserving the exact harness expectation. The reportable failure is tied to the annotated diagnostic text; wording churn can require blessed-output updates even when behavior remains correct. Because the test intentionally uses low-level operations, simplification by the compiler or library changes can hide the intended invalid access.

## Test/build signals
Expected signal: Miri should reject this test and match the inline diagnostic annotations. Annotated failures include `ERROR: is a dangling pointer (it has no provenance)`. No extra compiletest directives are present, so default Miri test configuration is the main build signal.
