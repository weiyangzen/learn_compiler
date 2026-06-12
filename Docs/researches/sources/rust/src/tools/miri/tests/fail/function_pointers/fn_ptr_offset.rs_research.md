# Research: sources/rust/src/tools/miri/tests/fail/function_pointers/fn_ptr_offset.rs

## Purpose
This failing test exercises Miri validation for function pointer provenance, call ABI compatibility, invalid casts, and attempts to execute non-function memory. Source comments describe: Validation makes this fail in the wrong place. The expected diagnostic centers on function pointer but it does not point to a function. Key exercised mechanisms include unsafe, transmute, and offset.

## Important APIs/data structures
Declared items: `fn f()`, and `fn main()`. Important exercised APIs/constructs: `unsafe`, `transmute`, and `offset`.

## Control flow
Execution enters `main` and drives the smallest sequence needed to reach the annotated behavior. Notable calls/macros in that path include `f`, `mem::transmute`, `wrapping_offset`, and `x`. Unsafe blocks or declarations are part of the control path, which is expected for a Miri UB/regression fixture. The `//~ ERROR` annotation marks the operation where the harness expects interpretation to stop.

## Dependencies
Imports/modules: `use std::mem`. Semantic dependencies include `unsafe`, `transmute`, and `offset`.

## Integration points
Miri compiletest fail harness and stderr pattern matching, and inline `//~ ERROR` annotations that bind source locations to diagnostics.

## Risks
Function pointer validity depends on provenance and ABI metadata; changes in pointer representation or function item coercions can move the failure point. The reportable failure is tied to the annotated diagnostic text; wording churn can require blessed-output updates even when behavior remains correct. Because the test intentionally uses low-level operations, simplification by the compiler or library changes can hide the intended invalid access.

## Test/build signals
Expected signal: Miri should reject this test and match the inline diagnostic annotations. Annotated failures include `ERROR: function pointer but it does not point to a function`. No extra compiletest directives are present, so default Miri test configuration is the main build signal.
