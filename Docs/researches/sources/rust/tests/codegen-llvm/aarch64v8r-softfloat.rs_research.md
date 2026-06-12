# Research: sources/rust/tests/codegen-llvm/aarch64v8r-softfloat.rs

## Purpose

`sources/rust/tests/codegen-llvm/aarch64v8r-softfloat.rs` is a LLVM IR codegen compiletest fixture. This fixture exercises Rust compiler code generation for aarch64v8r softfloat and checks the emitted output against stable patterns. It is scoped by compiletest metadata rather than by a standalone Cargo manifest.

## Important APIs/Data Structures

Functions/entry points: `pass_f64_C`, `pass_f32_pair_C`, `pass_f64_pair_C`, `pass_f64_Rust`, `pass_f32_pair_Rust`, `pass_f64_pair_Rust`. Imports/includes: `minicore::*`, `minicore`. Crate attributes/features: `crate_type = "lib"`, `feature(no_core, lang_items)`, `no_core`. The file carries 6 FileCheck-style expectation lines; prefixes `CHECK`; notable checked labels/symbols `i64`, `void`.

## Control Flow

Compiletest asks rustc to compile the crate, then FileCheck scans the emitted output. Within the source, the main callable anchors are `pass_f64_C`, `pass_f32_pair_C`, `pass_f64_pair_C`, `pass_f64_Rust`, `pass_f32_pair_Rust`, `pass_f64_pair_Rust`; most bodies are intentionally small so backend ABI, attribute, or instruction choices dominate the output.

## Dependencies

Dependencies are imports/includes `minicore::*`, `minicore`; the compiletest-provided `minicore` crate; LLVM target components `aarch64`; targets `aarch64v8r-unknown-none-softfloat`.

## Integration Points

It integrates with the Rust compiletest suite as a LLVM IR comparison case. The symbols `pass_f64_C`, `pass_f32_pair_C`, `pass_f64_pair_C`, `pass_f64_Rust`, `pass_f32_pair_Rust`, `pass_f64_pair_Rust` provide stable anchors for FileCheck, ABI lowering, optimizer, backend, or dependent-test behavior.

## Risks

Key risks: LLVM IR patterns can drift when attributes, ABI lowering, or optimization passes change; target-specific assumptions must stay aligned with the declared compiletest revisions; unsafe, FFI, or assembly snippets may encode ABI details that are easy to weaken accidentally.

## Test/Build Signals

Compiletest directives include: `add-minicore`; `compile-flags: --target aarch64v8r-unknown-none-softfloat -Zmerge-functions=disabled`; `needs-llvm-components: aarch64`. The file carries 6 FileCheck-style expectation lines; prefixes `CHECK`; notable checked labels/symbols `i64`, `void`. Expected signal is successful rustc LLVM IR emission followed by FileCheck matching on IR attributes, calls, layouts, or instructions.
