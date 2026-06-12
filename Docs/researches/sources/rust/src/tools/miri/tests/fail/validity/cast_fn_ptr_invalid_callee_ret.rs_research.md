# Research: sources/rust/src/tools/miri/tests/fail/validity/cast_fn_ptr_invalid_callee_ret.rs

## Purpose
This failing test exercises Miri validity checking for scalar values, references, boxes, function pointers, trait objects, uninhabited values, and recursive validation. Source comments describe: This function supposedly returns a `NonZero<u32>`, but actually returns something invalid in a way that; never materializes a bad `NonZero<u32>` value: we take a pointer to the return place and cast the pointer. The expected diagnostic centers on expected something greater or equal to 1. Key exercised mechanisms include unsafe, intrinsics, transmute, ptr, and NonZero.

## Important APIs/data structures
Declared items: `fn f() -> NonZero<u32>`, and `fn main()`. Important exercised APIs/constructs: `unsafe`, `intrinsics`, `transmute`, `ptr`, and `NonZero`.

## Control flow
Execution enters `main` and drives the smallest sequence needed to reach the annotated behavior. Notable calls/macros in that path include `custom_mir`, `f`, `ptr::addr_of_mut`, and `std::mem::transmute`. Unsafe blocks or declarations are part of the control path, which is expected for a Miri UB/regression fixture. The `//~ ERROR` annotation marks the operation where the harness expects interpretation to stop.

## Dependencies
Imports/modules: `use std::intrinsics::mir::*`, `use std::num::NonZero`, and `use std::ptr`. Crate/item attributes include `allow(internal_features)`, `feature(core_intrinsics, custom_mir)`, and `custom_mir(dialect = "runtime", phase = "optimized")`. Semantic dependencies include `unsafe`, `intrinsics`, `transmute`, `ptr`, and `NonZero`.

## Integration points
Miri compiletest fail harness and stderr pattern matching, inline `//~ ERROR` annotations that bind source locations to diagnostics, and Rust intrinsic lowering as interpreted by Miri.

## Risks
Validity failures can move when layout, niche, or scalar-valid-range rules evolve, especially for enums, dyn traits, and recursive containers. The reportable failure is tied to the annotated diagnostic text; wording churn can require blessed-output updates even when behavior remains correct. Because the test intentionally uses low-level operations, simplification by the compiler or library changes can hide the intended invalid access.

## Test/build signals
Expected signal: Miri should reject this test and match the inline diagnostic annotations. Annotated failures include `ERROR: expected something greater or equal to 1`. No extra compiletest directives are present, so default Miri test configuration is the main build signal.
