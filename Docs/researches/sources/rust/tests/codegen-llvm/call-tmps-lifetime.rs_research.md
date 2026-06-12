# Research: sources/rust/tests/codegen-llvm/call-tmps-lifetime.rs

## Purpose

`sources/rust/tests/codegen-llvm/call-tmps-lifetime.rs` is a LLVM IR codegen compiletest fixture. Test that temporary allocas used for call arguments have their lifetimes described by intrinsics. Const operand. Regression test for #98156. Temporary allocas are not required when passing as byval arguments. Pair of immediates. Regression test for #132014. Indirect argument with a higher alignment requirement than the type's. It is scoped by compiletest metadata rather than by a standalone Cargo manifest.

## Important APIs/Data Structures

Functions/entry points: `const_indirect`, `immediate_indirect`, `align_indirect`. Types/data structures: `struct Str`. Constants/statics: `C`, `u8`. Imports/includes: `minicore::*`, `minicore`. Crate attributes/features: `feature(no_core)`, `no_std`, `no_core`. The file carries 20 FileCheck-style expectation lines; prefixes `CHECK-LABEL`, `CHECK-NEXT`; notable checked labels/symbols `const_indirect`, `start`, `call`, `immediate_indirect`, `store`, `align_indirect`.

## Control Flow

Compiletest asks rustc to compile the crate, then FileCheck scans the emitted output. Within the source, the main callable anchors are `const_indirect`, `immediate_indirect`, `align_indirect`; most bodies are intentionally small so backend ABI, attribute, or instruction choices dominate the output.

## Dependencies

Dependencies are imports/includes `minicore::*`, `minicore`; the compiletest-provided `minicore` crate; LLVM target components `x86`; targets `i686-unknown-linux-gnu`.

## Integration Points

It integrates with the Rust compiletest suite as a LLVM IR comparison case. The symbols `const_indirect`, `immediate_indirect`, `align_indirect` provide stable anchors for FileCheck, ABI lowering, optimizer, backend, or dependent-test behavior.

## Risks

Key risks: LLVM IR patterns can drift when attributes, ABI lowering, or optimization passes change; target-specific assumptions must stay aligned with the declared compiletest revisions; unsafe, FFI, or assembly snippets may encode ABI details that are easy to weaken accidentally.

## Test/Build Signals

Compiletest directives include: `add-minicore`; `compile-flags: -Copt-level=1 -Cno-prepopulate-passes --crate-type=lib --target i686-unknown-linux-gnu`; `needs-llvm-components: x86`. The file carries 20 FileCheck-style expectation lines; prefixes `CHECK-LABEL`, `CHECK-NEXT`; notable checked labels/symbols `const_indirect`, `start`, `call`, `immediate_indirect`, `store`, `align_indirect`. Expected signal is successful rustc LLVM IR emission followed by FileCheck matching on IR attributes, calls, layouts, or instructions.
