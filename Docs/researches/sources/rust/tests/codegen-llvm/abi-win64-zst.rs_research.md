# Research: sources/rust/tests/codegen-llvm/abi-win64-zst.rs

## Purpose

`sources/rust/tests/codegen-llvm/abi-win64-zst.rs` is a LLVM IR codegen compiletest fixture. Also test what happens when using a Windows ABI on Linux. Make sure the argument is always passed when explicitly requesting a Windows ABI. Our goal here is to match clang: <https://clang.godbolt.org/z/Wr4jMWq3P>. The sysv64 ABI ignores ZST. For `extern "C"` functions, ZST are ignored on Linux put passed on Windows. It is scoped by compiletest metadata rather than by a standalone Cargo manifest.

## Important APIs/Data Structures

Functions/entry points: `pass_zst_win64`, `pass_zst_vectorcall`, `pass_zst_fastcall`, `pass_zst_sysv64`, `pass_zst_c`. Imports/includes: `minicore::*`, `minicore`. Crate attributes/features: `feature(no_core, rustc_attrs, abi_vectorcall)`, `no_core`, `crate_type = "lib"`. The file carries 3 FileCheck-style expectation lines; prefixes `CHECK`; notable checked labels/symbols `pass_zst_win64`, `pass_zst_vectorcall`, `pass_zst_sysv64`.

## Control Flow

Compiletest asks rustc to compile the crate, then FileCheck scans the emitted output. Within the source, the main callable anchors are `pass_zst_win64`, `pass_zst_vectorcall`, `pass_zst_fastcall`, `pass_zst_sysv64`, `pass_zst_c`; most bodies are intentionally small so backend ABI, attribute, or instruction choices dominate the output.

## Dependencies

Dependencies are imports/includes `minicore::*`, `minicore`; the compiletest-provided `minicore` crate; LLVM target components `x86`; targets `x86_64-pc-windows-gnu`, `x86_64-pc-windows-msvc`, `x86_64-unknown-linux-gnu`.

## Integration Points

It integrates with the Rust compiletest suite as a LLVM IR comparison case. The symbols `pass_zst_win64`, `pass_zst_vectorcall`, `pass_zst_fastcall`, `pass_zst_sysv64`, `pass_zst_c` provide stable anchors for FileCheck, ABI lowering, optimizer, backend, or dependent-test behavior.

## Risks

Key risks: LLVM IR patterns can drift when attributes, ABI lowering, or optimization passes change; target-specific assumptions must stay aligned with the declared compiletest revisions; unsafe, FFI, or assembly snippets may encode ABI details that are easy to weaken accidentally.

## Test/Build Signals

Compiletest directives include: `add-minicore`; `compile-flags: -Z merge-functions=disabled`; `revisions: windows-gnu`; `[windows-gnu] compile-flags: --target x86_64-pc-windows-gnu`; `[windows-gnu] needs-llvm-components: x86`; `revisions: windows-msvc`; `[windows-msvc] compile-flags: --target x86_64-pc-windows-msvc`; `[windows-msvc] needs-llvm-components: x86`; `revisions: linux`; `[linux] compile-flags: --target x86_64-unknown-linux-gnu`; `[linux] needs-llvm-components: x86`. The file carries 3 FileCheck-style expectation lines; prefixes `CHECK`; notable checked labels/symbols `pass_zst_win64`, `pass_zst_vectorcall`, `pass_zst_sysv64`. Expected signal is successful rustc LLVM IR emission followed by FileCheck matching on IR attributes, calls, layouts, or instructions.
