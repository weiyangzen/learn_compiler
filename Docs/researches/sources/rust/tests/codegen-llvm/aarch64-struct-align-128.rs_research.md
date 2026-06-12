# Research: sources/rust/tests/codegen-llvm/aarch64-struct-align-128.rs

## Purpose

`sources/rust/tests/codegen-llvm/aarch64-struct-align-128.rs` is a LLVM IR codegen compiletest fixture. Test that structs aligned to 128 bits are passed with the correct ABI on aarch64. Passed as `[i64 x 2]`, since it's an aggregate with size <= 128 bits, align < 128 bits. repr(transparent), so same as above. Passed as `[i64 x 2]`, since it's an aggregate with size <= 128 bits, align < 128 bits. Passed as `i128`, since it's an aggregate with size <= 128 bits, align = 128 bits. EXCEPT on Linux, where there's a special case to use its unadjusted alignment, making it the same as `Align8`, so it's be passed as `[i64 x. It is scoped by compiletest metadata rather than by a standalone Cargo manifest.

## Important APIs/Data Structures

Functions/entry points: `test_8`, `test_16`, `test_i128`, `test_packed`, `main`. Types/data structures: `struct Align8`, `struct Transparent8`, `struct Wrapped8`, `struct Align16`, `struct Transparent16`, `struct Wrapped16`, `struct I128`, `struct TransparentI128`, `struct WrappedI128`, `struct Packed`, `struct TransparentPacked`, `struct WrappedPacked`. Imports/includes: `minicore::*`, `minicore`. Crate attributes/features: `feature(no_core, lang_items)`, `crate_type = "lib"`, `no_core`.

## Control Flow

Compiletest asks rustc to compile the crate, then FileCheck scans the emitted output. Within the source, the main callable anchors are `test_8`, `test_16`, `test_i128`, `test_packed`, `main`; most bodies are intentionally small so backend ABI, attribute, or instruction choices dominate the output.

## Dependencies

Dependencies are imports/includes `minicore::*`, `minicore`; the compiletest-provided `minicore` crate; LLVM target components `aarch64`; targets `aarch64-unknown-linux-gnu`, `aarch64-apple-darwin`, `aarch64-pc-windows-msvc`.

## Integration Points

It integrates with the Rust compiletest suite as a LLVM IR comparison case. The symbols `test_8`, `test_16`, `test_i128`, `test_packed`, `main` provide stable anchors for FileCheck, ABI lowering, optimizer, backend, or dependent-test behavior.

## Risks

Key risks: LLVM IR patterns can drift when attributes, ABI lowering, or optimization passes change; target-specific assumptions must stay aligned with the declared compiletest revisions; unsafe, FFI, or assembly snippets may encode ABI details that are easy to weaken accidentally.

## Test/Build Signals

Compiletest directives include: `add-minicore`; `revisions: linux darwin win`; `[linux] compile-flags: --target aarch64-unknown-linux-gnu`; `[darwin] compile-flags: --target aarch64-apple-darwin`; `[win] compile-flags: --target aarch64-pc-windows-msvc`; `[linux] needs-llvm-components: aarch64`; `[darwin] needs-llvm-components: aarch64`; `[win] needs-llvm-components: aarch64`. There are no direct FileCheck expectations in this source; success is primarily compile/build completion or use by dependent tests. Expected signal is successful rustc LLVM IR emission followed by FileCheck matching on IR attributes, calls, layouts, or instructions.
