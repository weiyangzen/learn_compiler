# Research: sources/rust/tests/codegen-llvm/align-byval-alignment-mismatch.rs

## Purpose

`sources/rust/tests/codegen-llvm/align-byval-alignment-mismatch.rs` is a LLVM IR codegen compiletest fixture. Tests that we correctly copy arguments into allocas when the alignment of the byval argument is different from the alignment of the Rust type. For the following test cases: All of the `*_decreases_alignment` functions should codegen to a direct call, since the alignment is already sufficient. All off the `*_increases_alignment` functions should copy the argument to an alloca on i686-unknown-linux-gnu, since the alignment needs to be increased, and should codegen to a direct call on x86_64-unknown-linux-gnu, where. It is scoped by compiletest metadata rather than by a standalone Cargo manifest.

## Important APIs/Data Structures

Functions/entry points: `extern_c_align1`, `extern_c_align16`, `rust_to_c_increases_alignment`, `rust_to_c_decreases_alignment`, `extern_rust_align1`, `extern_rust_align16`, `c_to_rust_decreases_alignment`, `c_to_rust_increases_alignment`, `extern_rust_ref_align1`, `extern_rust_ref_align16`, `c_to_rust_ref_decreases_alignment`, `c_to_rust_ref_increases_alignment`. Types/data structures: `struct Align1`, `struct Align16`. Imports/includes: `minicore::*`, `minicore`. Crate attributes/features: `feature(no_core)`, `crate_type = "lib"`, `no_std`, `no_core`. The file carries 12 FileCheck-style expectation lines; prefixes `CHECK-LABEL`, `CHECK`, `CHECK-NEXT`; notable checked labels/symbols `rust_to_c_increases_alignment`, `rust_to_c_decreases_alignment`, `start`, `call`, `c_to_rust_decreases_alignment`, `c_to_rust_increases_alignment`, `c_to_rust_ref_decreases_alignment`, `c_to_rust_ref_increases_alignment`.

## Control Flow

Compiletest asks rustc to compile the crate, then FileCheck scans the emitted output. Within the source, the main callable anchors are `extern_c_align1`, `extern_c_align16`, `rust_to_c_increases_alignment`, `rust_to_c_decreases_alignment`, `extern_rust_align1`, `extern_rust_align16`, `c_to_rust_decreases_alignment`, `c_to_rust_increases_alignment`, `extern_rust_ref_align1`, `extern_rust_ref_align16`, `c_to_rust_ref_decreases_alignment`, `c_to_rust_ref_increases_alignment`; most bodies are intentionally small so backend ABI, attribute, or instruction choices dominate the output.

## Dependencies

Dependencies are imports/includes `minicore::*`, `minicore`; the compiletest-provided `minicore` crate; LLVM target components `x86`; targets `i686-unknown-linux-gnu`, `x86_64-unknown-linux-gnu`.

## Integration Points

It integrates with the Rust compiletest suite as a LLVM IR comparison case. The symbols `extern_c_align1`, `extern_c_align16`, `rust_to_c_increases_alignment`, `rust_to_c_decreases_alignment`, `extern_rust_align1`, `extern_rust_align16` provide stable anchors for FileCheck, ABI lowering, optimizer, backend, or dependent-test behavior.

## Risks

Key risks: LLVM IR patterns can drift when attributes, ABI lowering, or optimization passes change; target-specific assumptions must stay aligned with the declared compiletest revisions; unsafe, FFI, or assembly snippets may encode ABI details that are easy to weaken accidentally.

## Test/Build Signals

Compiletest directives include: `add-minicore`; `revisions:i686-linux x86_64-linux`; `compile-flags: -Cno-prepopulate-passes -Copt-level=1 -Cpanic=abort`; `[i686-linux] compile-flags: --target i686-unknown-linux-gnu`; `[i686-linux] needs-llvm-components: x86`; `[x86_64-linux] compile-flags: --target x86_64-unknown-linux-gnu`; `[x86_64-linux] needs-llvm-components: x86`. The file carries 12 FileCheck-style expectation lines; prefixes `CHECK-LABEL`, `CHECK`, `CHECK-NEXT`; notable checked labels/symbols `rust_to_c_increases_alignment`, `rust_to_c_decreases_alignment`, `start`, `call`, `c_to_rust_decreases_alignment`, `c_to_rust_increases_alignment`, `c_to_rust_ref_decreases_alignment`, `c_to_rust_ref_increases_alignment`. Expected signal is successful rustc LLVM IR emission followed by FileCheck matching on IR attributes, calls, layouts, or instructions.
