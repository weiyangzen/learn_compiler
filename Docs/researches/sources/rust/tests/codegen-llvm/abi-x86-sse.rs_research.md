# Research: sources/rust/tests/codegen-llvm/abi-x86-sse.rs

## Purpose

`sources/rust/tests/codegen-llvm/abi-x86-sse.rs` is a LLVM IR codegen compiletest fixture. Ensure this type is passed without ptr indirection on targets that require SSE2. It is scoped by compiletest metadata rather than by a standalone Cargo manifest.

## Important APIs/Data Structures

Functions/entry points: `sse_id`. Types/data structures: `struct Sse`, `trait Sized`, `trait MetaSized`, `trait PointeeSized`, `trait Copy`. Crate attributes/features: `feature(no_core, lang_items, rustc_attrs, repr_simd)`, `no_core`, `crate_type = "lib"`.

## Control Flow

Compiletest asks rustc to compile the crate, then FileCheck scans the emitted output. Within the source, the main callable anchors are `sse_id`; most bodies are intentionally small so backend ABI, attribute, or instruction choices dominate the output.

## Dependencies

Dependencies are LLVM target components `x86`; targets `x86_64-unknown-linux-gnu`, `i686-unknown-linux-gnu`, `i586-unknown-linux-gnu`.

## Integration Points

It integrates with the Rust compiletest suite as a LLVM IR comparison case. The symbols `sse_id` provide stable anchors for FileCheck, ABI lowering, optimizer, backend, or dependent-test behavior.

## Risks

Key risks: LLVM IR patterns can drift when attributes, ABI lowering, or optimization passes change; target-specific assumptions must stay aligned with the declared compiletest revisions.

## Test/Build Signals

Compiletest directives include: `compile-flags: -Z merge-functions=disabled`; `revisions: x86-64`; `[x86-64] compile-flags: --target x86_64-unknown-linux-gnu`; `[x86-64] needs-llvm-components: x86`; `revisions: x86-32`; `[x86-32] compile-flags: --target i686-unknown-linux-gnu`; `[x86-32] needs-llvm-components: x86`; `revisions: x86-32-nosse`; `[x86-32-nosse] compile-flags: --target i586-unknown-linux-gnu`; `[x86-32-nosse] needs-llvm-components: x86`. The file carries 1 FileCheck-style expectation lines; prefixes `FIXME`. Expected signal is successful rustc LLVM IR emission followed by FileCheck matching on IR attributes, calls, layouts, or instructions.
