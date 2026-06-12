# Research: sources/rust/src/tools/miri/tests/fail/validity/box-custom-alloc-invalid-alloc.rs

## Purpose
This failing test exercises Miri validity checking for scalar values, references, boxes, function pointers, trait objects, uninhabited values, and recursive validation. Source comments describe: Ensure that a box with a custom allocator detects when the allocator itself is invalid.; This should not need the aliasing model.. The expected diagnostic centers on uninitialized memory. Key exercised mechanisms include unsafe, transmute, ptr, MaybeUninit, Box, and repr.

## Important APIs/data structures
Declared items: `fn allocate(&self, _layout: Layout) -> Result<NonNull<[u8]>, std::alloc::AllocError>`, `fn deallocate(&self, _ptr: NonNull<u8>, _layout: Layout)`, `fn main()`, `type MyAlloc`, and `type MyBox`. Important exercised APIs/constructs: `unsafe`, `transmute`, `ptr`, `MaybeUninit`, `Box`, and `repr`.

## Control flow
Execution enters `main` and drives the smallest sequence needed to reach the annotated behavior. Notable calls/macros in that path include `allocate`, `unimplemented`, `deallocate`, `repr`, `NonNull::from`, `MaybeUninit::uninit`, and `std::mem::transmute`. Unsafe blocks or declarations are part of the control path, which is expected for a Miri UB/regression fixture. The `//~ ERROR` annotation marks the operation where the harness expects interpretation to stop.

## Dependencies
Imports/modules: `use std::alloc::Layout`, `use std::mem::MaybeUninit`, and `use std::ptr::NonNull`. Crate/item attributes include `feature(allocator_api)`, `allow(unused)`, and `repr(C)`. Semantic dependencies include `unsafe`, `transmute`, `ptr`, `MaybeUninit`, `Box`, and `repr`.

## Integration points
Miri compiletest fail harness and stderr pattern matching, and inline `//~ ERROR` annotations that bind source locations to diagnostics.

## Risks
Validity failures can move when layout, niche, or scalar-valid-range rules evolve, especially for enums, dyn traits, and recursive containers. The reportable failure is tied to the annotated diagnostic text; wording churn can require blessed-output updates even when behavior remains correct. Because the test intentionally uses low-level operations, simplification by the compiler or library changes can hide the intended invalid access.

## Test/build signals
Expected signal: Miri should reject this test and match the inline diagnostic annotations. Annotated failures include `ERROR: uninitialized memory`. No extra compiletest directives are present, so default Miri test configuration is the main build signal.
