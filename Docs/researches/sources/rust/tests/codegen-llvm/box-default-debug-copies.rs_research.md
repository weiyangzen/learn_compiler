# Research: sources/rust/tests/codegen-llvm/box-default-debug-copies.rs

## Purpose

`sources/rust/tests/codegen-llvm/box-default-debug-copies.rs` is a LLVM IR codegen compiletest fixture. Test to make sure that `<Box<T>>::default` does not create too many copies of `T` on the stack. in debug mode. This regressed in dd0620b86721ae8cae86736443acd3f72ba6fc32 to four `T` allocas. See https://github.com/rust-lang/rust/issues/136043 for more context. of checking for exactly two. It is scoped by compiletest metadata rather than by a standalone Cargo manifest.

## Important APIs/Data Structures

Functions/entry points: `default`, `box_default_single_copy`. Types/data structures: `struct Thing`. Crate attributes/features: `crate_type = "lib"`. The file carries 3 FileCheck-style expectation lines; prefixes `FIXME`, `CHECK-COUNT-2`, `CHECK-NOT`.

## Control Flow

Compiletest asks rustc to compile the crate, then FileCheck scans the emitted output. Within the source, the main callable anchors are `default`, `box_default_single_copy`; most bodies are intentionally small so backend ABI, attribute, or instruction choices dominate the output.

## Dependencies

Dependencies are Rust compiler test harness, rustc codegen, and LLVM/FileCheck output matching.

## Integration Points

It integrates with the Rust compiletest suite as a LLVM IR comparison case. The symbols `default`, `box_default_single_copy` provide stable anchors for FileCheck, ABI lowering, optimizer, backend, or dependent-test behavior.

## Risks

Key risks: LLVM IR patterns can drift when attributes, ABI lowering, or optimization passes change; negative checks can miss regressions if nearby positive anchors are renamed or removed.

## Test/Build Signals

Compiletest directives include: `compile-flags: -Copt-level=0`. The file carries 3 FileCheck-style expectation lines; prefixes `FIXME`, `CHECK-COUNT-2`, `CHECK-NOT`. Expected signal is successful rustc LLVM IR emission followed by FileCheck matching on IR attributes, calls, layouts, or instructions.
