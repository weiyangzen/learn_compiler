# Research: sources/rust/library/unwind/src/wasm.rs

## Purpose
This file implements a minimal libunwind shim for bare wasm targets using the native WebAssembly exception `throw` instruction. It exists so wasm exception support can be enabled without relying on a traditional platform libunwind.

## Important APIs/Data Structures
It defines `_Unwind_Reason_Code`, `_Unwind_Exception_Class`, `_Unwind_Word`, `_Unwind_Exception_Cleanup_Fn`, `_Unwind_Exception`, and a fixed `unwinder_private_data_size` of `2`. `_Unwind_DeleteException` invokes the cleanup callback when present. `_Unwind_RaiseException` either calls LLVM's `llvm.wasm.throw` intrinsic or traps with `core::arch::wasm::unreachable()`.

## Control Flow
For `target_os = "unknown"` with `panic = "unwind"`, global assembly defines the `__cpp_exception` tag that LLVM expects. Raising an exception is gated by `cfg_select!`: with unwind panics it declares and calls `wasm_throw` using the C++ exception tag value; otherwise it discards the exception pointer and emits a wasm unreachable.

## Dependencies
The file uses `core::arch::global_asm!`, `core::arch::wasm::unreachable`, the `cfg_select!` macro, and LLVM's `llvm.wasm.throw` intrinsic. It intentionally avoids defining `__cpp_exception` for Emscripten and WASI, where external toolchains should provide it.

## Integration Points
It integrates with Rust's `panic_unwind` runtime on `wasm*-unknown-unknown` when users explicitly build with unwinding enabled. The chosen tag currently pretends to be C++ exception handling and therefore aligns with LLVM's WebAssembly EH lowering.

## Risks
Wasm exception support is highly configuration-sensitive. Emitting `throw` for targets that do not support exceptions can fail at load time, so the `panic = "unwind"` gating is critical. The use of the C++ exception tag is a compatibility compromise and could conflict with future Rust-specific wasm EH conventions.

## Test/Build Signals
Signals include successful `-Z build-std -C panic=unwind` builds for `wasm32-unknown-unknown`, link checks for `__cpp_exception`, and negative coverage that `panic=abort` paths do not emit wasm `throw`. Emscripten/WASI builds should verify the tag remains externally supplied.
