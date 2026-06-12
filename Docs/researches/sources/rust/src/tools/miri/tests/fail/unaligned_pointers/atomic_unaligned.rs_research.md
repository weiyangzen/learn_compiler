# Research: sources/rust/src/tools/miri/tests/fail/unaligned_pointers/atomic_unaligned.rs

## Purpose
This failing test exercises Miri alignment checks for references, raw pointers, atomics, packed fields, dynamic alignment, and promised alignment metadata. Source comments describe: Do a 4-aligned u64 atomic access. That should be UB on all platforms,; even if u64 only has alignment 4.. The expected diagnostic centers on accessing memory with alignment 4, but alignment 8 is required. Key exercised mechanisms include unsafe, intrinsics, Atomic, Ordering, ptr, and align.

## Important APIs/data structures
Declared items: `fn main()`. Important exercised APIs/constructs: `unsafe`, `intrinsics`, `Atomic`, `Ordering`, `ptr`, and `align`.

## Control flow
Execution enters `main` and drives the smallest sequence needed to reach the annotated behavior. Unsafe blocks or declarations are part of the control path, which is expected for a Miri UB/regression fixture. The `//~ ERROR` annotation marks the operation where the harness expects interpretation to stop.

## Dependencies
Imports/modules: `use std::intrinsics`. Crate/item attributes include `feature(core_intrinsics)`. Semantic dependencies include `unsafe`, `intrinsics`, `Atomic`, `Ordering`, `ptr`, and `align`.

## Integration points
Miri compiletest fail harness and stderr pattern matching, inline `//~ ERROR` annotations that bind source locations to diagnostics, and Rust intrinsic lowering as interpreted by Miri.

## Risks
Alignment checks depend on layout, target pointer width, and whether an operation creates a reference or only a raw pointer. The reportable failure is tied to the annotated diagnostic text; wording churn can require blessed-output updates even when behavior remains correct. Because the test intentionally uses low-level operations, simplification by the compiler or library changes can hide the intended invalid access.

## Test/build signals
Expected signal: Miri should reject this test and match the inline diagnostic annotations. Annotated failures include `ERROR: accessing memory with alignment 4, but alignment 8 is required`. No extra compiletest directives are present, so default Miri test configuration is the main build signal.
