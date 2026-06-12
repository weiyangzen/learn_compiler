# Research: sources/rust/tests/mir-opt/box_conditional_drop_allocator.rs

## Purpose
This standalone test crate is a MIR optimization test focused on MIR dump expectations for compiler transformation behavior. It feeds small Rust constructs to the compiler so the test harness can compare generated or optimized MIR against embedded dump and check directives. Source comments identify the local concern as: Regression test for #131082. Testing that the allocator of a Box is dropped in conditional drops

## Important APIs/Data Structures
- Defined items: struct `DropAllocator`; struct `HasDrop`; `impl Drop for DropAllocator`; `impl Drop for HasDrop`.
- Function surface: `allocate`, `deallocate`, `drop`, `main`.
- Type and value anchors: `DropAllocator`, `HasDrop`.

## Control Flow
- Entry and helper functions: `allocate`, `deallocate`, `drop`, `main`.
- Notable call-like expressions or macro invocations include `feature`, `new_in`.

## Dependencies
- `use` imports: `std::alloc::{AllocError, Allocator, Global, Layout}`; `std::ptr::NonNull`.
- Unstable features enabled: `allocator_api`.

## Integration Points
- test-mir-pass: test-mir-pass: ElaborateDrops
- EMIT_MIR targets: // EMIT_MIR box_conditional_drop_allocator.main.ElaborateDrops.diff
- Integrated with the MIR-opt compiletest suite, where `EMIT_MIR` artifacts and `CHECK` comments bind source constructs to expected MIR after specific passes.

## Risks
- MIR textual output and optimization pass names are sensitive to compiler-internal refactors; harmless lowering changes can require expectation updates.
- The small source snippets often encode edge cases, so simplifying apparently unused expressions can remove the condition being tested.
- The file contains unsafe operations or attributes, so edits must preserve the exact operation being tested rather than merely compiling successfully.

## Test/Build Signals
- Compiletest directives present: skip-filecheck; test-mir-pass: ElaborateDrops; needs-unwind.
- MIR dump expectations present (1 `EMIT_MIR` lines).
