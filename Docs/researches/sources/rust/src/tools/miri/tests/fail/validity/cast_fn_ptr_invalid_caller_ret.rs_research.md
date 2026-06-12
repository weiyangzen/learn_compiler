# Research: sources/rust/src/tools/miri/tests/fail/validity/cast_fn_ptr_invalid_caller_ret.rs

## Purpose
This failing test exercises Miri validity checking for scalar values, references, boxes, function pointers, trait objects, uninhabited values, and recursive validation. Source comments describe: Cast a function pointer such that when returning, the return value gets transmuted; from raw ptr to reference. This is ABI-compatible, so it's not the call that. The expected diagnostic centers on encountered a null reference. Key exercised mechanisms include unsafe, transmute, and ptr.

## Important APIs/data structures
Declared items: `fn main()`, and `fn f() -> *const i32`. Important exercised APIs/constructs: `unsafe`, `transmute`, and `ptr`.

## Control flow
Execution enters `main` and drives the smallest sequence needed to reach the annotated behavior. Notable calls/macros in that path include `f`, `std::mem::transmute`, and `g`. Unsafe blocks or declarations are part of the control path, which is expected for a Miri UB/regression fixture. The `//~ ERROR` annotation marks the operation where the harness expects interpretation to stop.

## Dependencies
Imports/modules: none beyond the Rust prelude and items declared in the file. Semantic dependencies include `unsafe`, `transmute`, and `ptr`.

## Integration points
Miri compiletest fail harness and stderr pattern matching, and inline `//~ ERROR` annotations that bind source locations to diagnostics.

## Risks
Validity failures can move when layout, niche, or scalar-valid-range rules evolve, especially for enums, dyn traits, and recursive containers. The reportable failure is tied to the annotated diagnostic text; wording churn can require blessed-output updates even when behavior remains correct. Because the test intentionally uses low-level operations, simplification by the compiler or library changes can hide the intended invalid access.

## Test/build signals
Expected signal: Miri should reject this test and match the inline diagnostic annotations. Annotated failures include `ERROR: encountered a null reference`. No extra compiletest directives are present, so default Miri test configuration is the main build signal.
