# Research: sources/rust/tests/codegen-llvm/align-struct.rs

## Purpose

`sources/rust/tests/codegen-llvm/align-struct.rs` is a LLVM IR codegen compiletest fixture. 32bit MSVC does not align things properly so we suppress high alignment annotations (#112480) This has the extra field in B to ensure it's not ScalarPair, and thus that the test actually emits it via memory, not `insertvalue`. For issue 54028: make sure that we are specifying the correct alignment for fields of aligned structs It is scoped by compiletest metadata rather than by a standalone Cargo manifest.

## Important APIs/Data Structures

Functions/entry points: `align64`, `align64_load`, `nested64`, `enum4`, `enum64`. Types/data structures: `struct Align64`, `struct Nested64`, `enum Enum4`, `enum Enum64`. Crate attributes/features: `crate_type = "lib"`. The file carries 11 FileCheck-style expectation lines; prefixes `CHECK-LABEL`, `CHECK`; notable checked labels/symbols `align64`, `call`, `align64_load`, `nested64`, `enum4`, `enum64`.

## Control Flow

Compiletest asks rustc to compile the crate, then FileCheck scans the emitted output. Within the source, the main callable anchors are `align64`, `align64_load`, `nested64`, `enum4`, `enum64`; most bodies are intentionally small so backend ABI, attribute, or instruction choices dominate the output.

## Dependencies

Dependencies are Rust compiler test harness, rustc codegen, and LLVM/FileCheck output matching.

## Integration Points

It integrates with the Rust compiletest suite as a LLVM IR comparison case. The symbols `align64`, `align64_load`, `nested64`, `enum4`, `enum64` provide stable anchors for FileCheck, ABI lowering, optimizer, backend, or dependent-test behavior.

## Risks

Key risks: LLVM IR patterns can drift when attributes, ABI lowering, or optimization passes change.

## Test/Build Signals

Compiletest directives include: `compile-flags: -C no-prepopulate-passes -Z mir-opt-level=0`; `ignore-i686-pc-windows-msvc`; `ignore-i686-pc-windows-gnu`. The file carries 11 FileCheck-style expectation lines; prefixes `CHECK-LABEL`, `CHECK`; notable checked labels/symbols `align64`, `call`, `align64_load`, `nested64`, `enum4`, `enum64`. Expected signal is successful rustc LLVM IR emission followed by FileCheck matching on IR attributes, calls, layouts, or instructions.
