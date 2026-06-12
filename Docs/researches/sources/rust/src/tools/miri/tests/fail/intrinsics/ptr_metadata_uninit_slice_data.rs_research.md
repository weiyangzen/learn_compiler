# Research: sources/rust/src/tools/miri/tests/fail/intrinsics/ptr_metadata_uninit_slice_data.rs

## Purpose
This failing test exercises Miri implementations of Rust intrinsics, including arithmetic preconditions, pointer arithmetic, SIMD operations, validity checks, and intrinsic fallback behavior. Source comments describe: This disables validation and uses custom MIR hit exactly the UB in the intrinsic,; rather than getting UB from the typed load or parameter passing.. The expected diagnostic centers on /Undefined Behavior: .* but memory is uninitialized/. Key exercised mechanisms include unsafe, intrinsics, ptr, MaybeUninit, and load.

## Important APIs/data structures
Declared items: `fn deref_meta(p: *const *const [i32]) -> usize`, and `fn main()`. Important exercised APIs/constructs: `unsafe`, `intrinsics`, `ptr`, `MaybeUninit`, and `load`.

## Control flow
Execution enters `main` and drives the smallest sequence needed to reach the annotated behavior. Notable calls/macros in that path include `n`, `custom_mir`, `deref_meta`, `uninit`, `as_mut_ptr`, `as_ptr`, and `cast`. Unsafe blocks or declarations are part of the control path, which is expected for a Miri UB/regression fixture. The `//~ ERROR` annotation marks the operation where the harness expects interpretation to stop.

## Dependencies
Imports/modules: `use std::intrinsics::mir::*`. Crate/item attributes include `feature(core_intrinsics, custom_mir)`, and `custom_mir(dialect = "runtime")`. Semantic dependencies include `unsafe`, `intrinsics`, `ptr`, `MaybeUninit`, and `load`.

## Integration points
Miri compiletest fail harness and stderr pattern matching, inline `//~ ERROR` annotations that bind source locations to diagnostics, and Rust intrinsic lowering as interpreted by Miri.

## Risks
Intrinsic semantics are tightly coupled to rustc and LLVM contracts; diagnostic wording and edge-case preconditions can drift as intrinsics are stabilized or reimplemented. The reportable failure is tied to the annotated diagnostic text; wording churn can require blessed-output updates even when behavior remains correct. Because the test intentionally uses low-level operations, simplification by the compiler or library changes can hide the intended invalid access.

## Test/build signals
Expected signal: Miri should reject this test and match the inline diagnostic annotations. Annotated failures include `ERROR: /Undefined Behavior: .* but memory is uninitialized/`. No extra compiletest directives are present, so default Miri test configuration is the main build signal.
