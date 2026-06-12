# Research: sources/rust/library/stdarch/crates/core_arch/src/wasm32/atomic.rs

## Purpose

This file exposes WebAssembly atomic wait and notify intrinsics for wasm32. It wraps LLVM WebAssembly atomic-memory intrinsics in Rust functions annotated with the wasm `atomics` target feature and unstable `stdarch_wasm_atomic_wait` API status.

## Important APIs and Data Structures

- The `unsafe extern "unadjusted"` block declares LLVM intrinsics for `llvm.wasm.memory.atomic.wait32`, `llvm.wasm.memory.atomic.wait64`, and `llvm.wasm.memory.atomic.notify`.
- `memory_atomic_wait32(ptr: *mut i32, expression: i32, timeout_ns: i64) -> i32` maps to `memory.atomic.wait32`.
- `memory_atomic_wait64(ptr: *mut i64, expression: i64, timeout_ns: i64) -> i32` maps to `memory.atomic.wait64`.
- `memory_atomic_notify(ptr: *mut i32, waiters: u32) -> u32` maps to `memory.atomic.notify`, converting the count through `i32` for the LLVM declaration and back to `u32`.
- Each public wrapper carries `#[target_feature(enable = "atomics")]`, `#[doc(alias(...))]`, `#[inline]`, and an unstable feature attribute.

## Control Flow

Each public function is a direct wrapper. The wait functions pass the pointer, expected value, and timeout to the corresponding LLVM intrinsic and return the integer status code. The notify function casts the waiter count to `i32`, invokes the LLVM intrinsic, and casts the return value to `u32`. There is no local validation of pointer alignment, shared-memory availability, or timeout semantics.

## Dependencies

The file depends on LLVM wasm intrinsic symbols by `#[link_name]`, Rust's `unsafe extern "unadjusted"` ABI, the wasm atomics target feature, and, under `cfg(test)`, `stdarch_test::assert_instr` to verify emitted wasm instructions.

## Integration Points

`wasm32/mod.rs` declares this as `mod atomic` and re-exports it under the unstable `stdarch_wasm_atomic_wait` feature. These functions are the public `core_arch::wasm32` entry points for blocking waits and notifications in wasm threads. The documentation explicitly links the wait functions with `memory_atomic_notify` as the wakeup mechanism.

## Risks

The APIs are unsafe because the caller supplies raw pointers into wasm linear memory and must satisfy the WebAssembly atomic-memory requirements. Calling them without the atomics target feature or shared-memory runtime support may be invalid outside the compile-time annotations. Wait operations can block indefinitely when passed a negative timeout. The notify count cast from `u32` to `i32` mirrors the intrinsic signature but can reinterpret values above `i32::MAX` before the final `u32` return cast.

## Test and Build Signals

Under tests, each wrapper is annotated with `assert_instr` for the expected wasm instruction: `memory.atomic.wait32`, `memory.atomic.wait64`, and `memory.atomic.notify`. Build correctness also depends on the LLVM intrinsic names resolving for wasm32 and on compilation with the `atomics` target feature support.
