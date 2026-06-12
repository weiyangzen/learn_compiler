# Research: sources/rust/tests/codegen-llvm/addr-of-mutate.rs

## Purpose

`sources/rust/tests/codegen-llvm/addr-of-mutate.rs` is a LLVM IR codegen compiletest fixture. Test for the absence of `readonly` on the argument when it is mutated via `&raw const`. See <https://github.com/rust-lang/rust/issues/111502>. If going through a deref (and there are no other mutating accesses), then `readonly` is fine. It is scoped by compiletest metadata rather than by a standalone Cargo manifest.

## Important APIs/Data Structures

Functions/entry points: `foo`, `second`, `third`. Crate attributes/features: `crate_type = "lib"`. The file carries 3 FileCheck-style expectation lines; prefixes `CHECK`; notable checked labels/symbols `i8`, `i1`.

## Control Flow

Compiletest asks rustc to compile the crate, then FileCheck scans the emitted output. Within the source, the main callable anchors are `foo`, `second`, `third`; most bodies are intentionally small so backend ABI, attribute, or instruction choices dominate the output.

## Dependencies

Dependencies are Rust compiler test harness, rustc codegen, and LLVM/FileCheck output matching.

## Integration Points

It integrates with the Rust compiletest suite as a LLVM IR comparison case. The symbols `foo`, `second`, `third` provide stable anchors for FileCheck, ABI lowering, optimizer, backend, or dependent-test behavior.

## Risks

Key risks: LLVM IR patterns can drift when attributes, ABI lowering, or optimization passes change; unsafe, FFI, or assembly snippets may encode ABI details that are easy to weaken accidentally.

## Test/Build Signals

Compiletest directives include: `compile-flags: -C opt-level=3 -C no-prepopulate-passes`. The file carries 3 FileCheck-style expectation lines; prefixes `CHECK`; notable checked labels/symbols `i8`, `i1`. Expected signal is successful rustc LLVM IR emission followed by FileCheck matching on IR attributes, calls, layouts, or instructions.
