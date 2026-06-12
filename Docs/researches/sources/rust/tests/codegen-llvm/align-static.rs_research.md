# Research: sources/rust/tests/codegen-llvm/align-static.rs

## Purpose

`sources/rust/tests/codegen-llvm/align-static.rs` is a LLVM IR codegen compiletest fixture. This fixture exercises Rust compiler code generation for align static and checks the emitted output against stable patterns. It is scoped by compiletest metadata rather than by a standalone Cargo manifest.

## Important APIs/Data Structures

Functions/entry points: none declared directly. Constants/statics: `STATIC_ALIGN`, `ALIGN_SPECIFIED_TWICE_1`, `ALIGN_SPECIFIED_TWICE_2`, `ALIGN_SPECIFIED_TWICE_3`. Crate attributes/features: `crate_type = "lib"`, `feature(static_align)`. The file carries 8 FileCheck-style expectation lines; prefixes `CHECK`, `CHECK-SAME`; notable checked labels/symbols `STATIC_ALIGN`, `align`, `ALIGN_SPECIFIED_TWICE_1`, `ALIGN_SPECIFIED_TWICE_2`, `ALIGN_SPECIFIED_TWICE_3`.

## Control Flow

Compiletest compiles the file and validates emitted output or downstream use. The source has little runtime control flow; its value is in declarations, attributes, and backend-visible type layout.

## Dependencies

Dependencies are Rust compiler test harness, rustc codegen, and LLVM/FileCheck output matching.

## Integration Points

It integrates with the Rust compiletest suite as a LLVM IR comparison case and supplies source-level coverage for the behavior encoded by the file name and directives.

## Risks

Key risks: LLVM IR patterns can drift when attributes, ABI lowering, or optimization passes change.

## Test/Build Signals

Compiletest directives include: `compile-flags: -C no-prepopulate-passes -Z mir-opt-level=0`. The file carries 8 FileCheck-style expectation lines; prefixes `CHECK`, `CHECK-SAME`; notable checked labels/symbols `STATIC_ALIGN`, `align`, `ALIGN_SPECIFIED_TWICE_1`, `ALIGN_SPECIFIED_TWICE_2`, `ALIGN_SPECIFIED_TWICE_3`. Expected signal is successful rustc LLVM IR emission followed by FileCheck matching on IR attributes, calls, layouts, or instructions.
