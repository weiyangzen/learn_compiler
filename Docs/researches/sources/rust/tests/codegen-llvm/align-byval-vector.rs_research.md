# Research: sources/rust/tests/codegen-llvm/align-byval-vector.rs

## Purpose

`sources/rust/tests/codegen-llvm/align-byval-vector.rs` is a LLVM IR codegen compiletest fixture. Tests that aggregates containing vector types get their alignment increased to 16 on Darwin. This tests that we recursively check for vector types, not just at the top level. It is scoped by compiletest metadata rather than by a standalone Cargo manifest.

## Important APIs/Data Structures

Functions/entry points: `f`, `g`, `main`. Types/data structures: `struct i32x4`, `struct Foo`, `struct DoubleFoo`. Imports/includes: `minicore::*`, `minicore`. Crate attributes/features: `feature(no_core, repr_simd, simd_ffi)`, `crate_type = "lib"`, `no_std`, `no_core`.

## Control Flow

Compiletest asks rustc to compile the crate, then FileCheck scans the emitted output. Within the source, the main callable anchors are `f`, `g`, `main`; most bodies are intentionally small so backend ABI, attribute, or instruction choices dominate the output.

## Dependencies

Dependencies are imports/includes `minicore::*`, `minicore`; the compiletest-provided `minicore` crate; LLVM target components `x86`; targets `i686-unknown-linux-gnu`, `i686-apple-darwin`.

## Integration Points

It integrates with the Rust compiletest suite as a LLVM IR comparison case. The symbols `f`, `g`, `main` provide stable anchors for FileCheck, ABI lowering, optimizer, backend, or dependent-test behavior.

## Risks

Key risks: LLVM IR patterns can drift when attributes, ABI lowering, or optimization passes change; target-specific assumptions must stay aligned with the declared compiletest revisions; unsafe, FFI, or assembly snippets may encode ABI details that are easy to weaken accidentally.

## Test/Build Signals

Compiletest directives include: `add-minicore`; `revisions:x86-linux x86-darwin`; `[x86-linux] compile-flags: --target i686-unknown-linux-gnu`; `[x86-linux] needs-llvm-components: x86`; `[x86-darwin] compile-flags: --target i686-apple-darwin`; `[x86-darwin] needs-llvm-components: x86`. There are no direct FileCheck expectations in this source; success is primarily compile/build completion or use by dependent tests. Expected signal is successful rustc LLVM IR emission followed by FileCheck matching on IR attributes, calls, layouts, or instructions.
