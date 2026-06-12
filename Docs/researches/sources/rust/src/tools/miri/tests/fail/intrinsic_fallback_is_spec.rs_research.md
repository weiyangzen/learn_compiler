# Research: sources/rust/src/tools/miri/tests/fail/intrinsic_fallback_is_spec.rs

## Purpose
This failing test exercises a focused Miri regression case. The expected diagnostic centers on can only use intrinsic fallback bodies that exactly reflect the specification. Key exercised mechanisms include intrinsics, unwind, and ptr.

## Important APIs/data structures
Declared items: `fn main()`. Important exercised APIs/constructs: `intrinsics`, `unwind`, and `ptr`.

## Control flow
Execution enters `main` and drives the smallest sequence needed to reach the annotated behavior. Notable calls/macros in that path include `std::ptr::null`. The `//~ ERROR` annotation marks the operation where the harness expects interpretation to stop.

## Dependencies
Imports/modules: none beyond the Rust prelude and items declared in the file. Crate/item attributes include `feature(intrinsics, rustc_attrs)`, `rustc_intrinsic`, `rustc_nounwind`, `rustc_do_not_const_check`, and `inline`. Semantic dependencies include `intrinsics`, `unwind`, and `ptr`.

## Integration points
Miri compiletest fail harness and stderr pattern matching, and inline `//~ ERROR` annotations that bind source locations to diagnostics.

## Risks
The fixture is a narrow regression test, so its value depends on preserving the exact harness expectation. The reportable failure is tied to the annotated diagnostic text; wording churn can require blessed-output updates even when behavior remains correct. Because the test intentionally uses low-level operations, simplification by the compiler or library changes can hide the intended invalid access.

## Test/build signals
Expected signal: Miri should reject this test and match the inline diagnostic annotations. Annotated failures include `ERROR: can only use intrinsic fallback bodies that exactly reflect the specification`. No extra compiletest directives are present, so default Miri test configuration is the main build signal.
