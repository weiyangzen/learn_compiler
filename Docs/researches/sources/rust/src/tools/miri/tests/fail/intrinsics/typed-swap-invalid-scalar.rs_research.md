# Research: sources/rust/src/tools/miri/tests/fail/intrinsics/typed-swap-invalid-scalar.rs

## Purpose
This failing test exercises Miri implementations of Rust intrinsics, including arithmetic preconditions, pointer arithmetic, SIMD operations, validity checks, and intrinsic fallback behavior. Source comments describe: We run the test twice, with either the left or the right side being invalid.. The expected diagnostic centers on constructing invalid value. Key exercised mechanisms include unsafe, intrinsics, and ptr.

## Important APIs/data structures
Declared items: `fn invalid_scalar()`, and `fn main()`. Important exercised APIs/constructs: `unsafe`, `intrinsics`, and `ptr`.

## Control flow
Execution enters `main` and drives the smallest sequence needed to reach the annotated behavior. Notable calls/macros in that path include `invalid_scalar`, `addr_of_mut`, and `typed_swap_nonoverlapping`. Unsafe blocks or declarations are part of the control path, which is expected for a Miri UB/regression fixture. The `//~ ERROR` annotation marks the operation where the harness expects interpretation to stop.

## Dependencies
Imports/modules: `use std::intrinsics::typed_swap_nonoverlapping`, and `use std::ptr::addr_of_mut`. Crate/item attributes include `feature(core_intrinsics)`, and `feature(rustc_attrs)`. Semantic dependencies include `unsafe`, `intrinsics`, and `ptr`.

## Integration points
Miri compiletest fail harness and stderr pattern matching, inline `//~ ERROR` annotations that bind source locations to diagnostics, and Rust intrinsic lowering as interpreted by Miri.

## Risks
Intrinsic semantics are tightly coupled to rustc and LLVM contracts; diagnostic wording and edge-case preconditions can drift as intrinsics are stabilized or reimplemented. The reportable failure is tied to the annotated diagnostic text; wording churn can require blessed-output updates even when behavior remains correct. Because the test intentionally uses low-level operations, simplification by the compiler or library changes can hide the intended invalid access.

## Test/build signals
Expected signal: Miri should reject this test and match the inline diagnostic annotations. Annotated failures include `ERROR: constructing invalid value`. No extra compiletest directives are present, so default Miri test configuration is the main build signal.
