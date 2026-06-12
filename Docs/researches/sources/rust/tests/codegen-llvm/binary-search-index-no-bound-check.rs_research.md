# Research: sources/rust/tests/codegen-llvm/binary-search-index-no-bound-check.rs

## Purpose

`sources/rust/tests/codegen-llvm/binary-search-index-no-bound-check.rs` is a LLVM IR codegen compiletest fixture. Make sure no bounds checks are emitted when slicing or indexing with an index from `binary_search`. Similarly, check that `partition_point` is known to return a valid fencepost. This just makes sure that the subsequent function is looking for the absence of something that might actually be there. It is scoped by compiletest metadata rather than by a standalone Cargo manifest.

## Important APIs/Data Structures

Functions/entry points: `binary_search_index_no_bounds_check`, `unknown_split`, `partition_point_split_no_bounds_check`. Crate attributes/features: `crate_type = "lib"`. The file carries 8 FileCheck-style expectation lines; prefixes `CHECK-LABEL`, `CHECK-NOT`, `CHECK`; notable checked labels/symbols `binary_search_index_no_bounds_check`, `panic`, `slice_index_fail`, `panic_bounds_check`, `unknown_split`, `call`, `partition_point_split_no_bounds_check`.

## Control Flow

Compiletest asks rustc to compile the crate, then FileCheck scans the emitted output. Within the source, the main callable anchors are `binary_search_index_no_bounds_check`, `unknown_split`, `partition_point_split_no_bounds_check`; most bodies are intentionally small so backend ABI, attribute, or instruction choices dominate the output.

## Dependencies

Dependencies are Rust compiler test harness, rustc codegen, and LLVM/FileCheck output matching.

## Integration Points

It integrates with the Rust compiletest suite as a LLVM IR comparison case. The symbols `binary_search_index_no_bounds_check`, `unknown_split`, `partition_point_split_no_bounds_check` provide stable anchors for FileCheck, ABI lowering, optimizer, backend, or dependent-test behavior.

## Risks

Key risks: LLVM IR patterns can drift when attributes, ABI lowering, or optimization passes change; negative checks can miss regressions if nearby positive anchors are renamed or removed.

## Test/Build Signals

Compiletest directives include: `compile-flags: -Copt-level=3`. The file carries 8 FileCheck-style expectation lines; prefixes `CHECK-LABEL`, `CHECK-NOT`, `CHECK`; notable checked labels/symbols `binary_search_index_no_bounds_check`, `panic`, `slice_index_fail`, `panic_bounds_check`, `unknown_split`, `call`, `partition_point_split_no_bounds_check`. Expected signal is successful rustc LLVM IR emission followed by FileCheck matching on IR attributes, calls, layouts, or instructions.
