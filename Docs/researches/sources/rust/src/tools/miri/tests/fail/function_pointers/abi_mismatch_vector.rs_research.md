# Research: sources/rust/src/tools/miri/tests/fail/function_pointers/abi_mismatch_vector.rs

## Purpose
This failing test exercises Miri validation for function pointer provenance, call ABI compatibility, invalid casts, and attempts to execute non-function memory. Source comments describe: These two vector types have the same size but are still not compatible.. The expected diagnostic centers on type std::simd::Simd<u32, 8> passing argument of type std::simd::Simd<u64, 4>. Key exercised mechanisms include unsafe, simd, and transmute.

## Important APIs/data structures
Declared items: `fn main()`, and `fn f(_: simd::u32x8)`. Important exercised APIs/constructs: `unsafe`, `simd`, and `transmute`.

## Control flow
Execution enters `main` and drives the smallest sequence needed to reach the annotated behavior. Notable calls/macros in that path include `f`, `g`, and `Default::default`. Unsafe blocks or declarations are part of the control path, which is expected for a Miri UB/regression fixture. The `//~ ERROR` annotation marks the operation where the harness expects interpretation to stop.

## Dependencies
Imports/modules: `use std::simd`. Crate/item attributes include `feature(portable_simd)`. Semantic dependencies include `unsafe`, `simd`, and `transmute`.

## Integration points
Miri compiletest fail harness and stderr pattern matching, and inline `//~ ERROR` annotations that bind source locations to diagnostics.

## Risks
Function pointer validity depends on provenance and ABI metadata; changes in pointer representation or function item coercions can move the failure point. The reportable failure is tied to the annotated diagnostic text; wording churn can require blessed-output updates even when behavior remains correct. Because the test intentionally uses low-level operations, simplification by the compiler or library changes can hide the intended invalid access.

## Test/build signals
Expected signal: Miri should reject this test and match the inline diagnostic annotations. Annotated failures include `ERROR: type std::simd::Simd<u32, 8> passing argument of type std::simd::Simd<u64, 4>`. No extra compiletest directives are present, so default Miri test configuration is the main build signal.
