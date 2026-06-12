# Research: sources/rust/library/stdarch/crates/core_arch/src/loongarch32/mod.rs

## Purpose

This module exposes unstable LoongArch32 architecture intrinsics for cache and control/status register operations. It is a thin Rust-facing layer over LLVM LoongArch 32-bit intrinsics, with const-generic immediate validation before emitting privileged or low-level instructions.

## Important APIs/Data Structures

The public APIs are `cacop<const IMM5, const IMM_S12>(b)`, `csrrd<const IMM14>()`, `csrwr<const IMM14>(a)`, and `csrxchg<const IMM14>(a, b)`. They are all `unsafe`, `#[inline(always)]`, and gated by the unstable `stdarch_loongarch` feature.

The private extern bindings map directly to LLVM names: `llvm.loongarch.cacop.w`, `llvm.loongarch.csrrd.w`, `llvm.loongarch.csrwr.w`, and `llvm.loongarch.csrxchg.w`. The Rust ABI declaration uses `unsafe extern "unadjusted"` and allows `improper_ctypes`, because these are compiler intrinsic entry points rather than normal C ABI functions.

## Control Flow

Each exported function validates its const immediate operands with `static_assert_uimm_bits!` or `static_assert_simm_bits!`, then calls the matching private LLVM intrinsic. `cacop` checks a 5-bit unsigned operation selector and a signed 12-bit offset, then passes the base register argument through. CSR helpers check a 14-bit unsigned CSR number, then call the read, write, or exchange intrinsic and return the old or read CSR value as `i32`.

There is no branching, allocation, or local state. The important behavior is compile-time operand-range enforcement followed by a single intrinsic call.

## Dependencies

The module imports `crate::arch::asm`, although this file does not use inline assembly directly. It depends on the `static_assert_*_bits!` macros being available in the surrounding `core_arch` context, and on LLVM providing the LoongArch `.w` intrinsic symbols with the expected signatures.

## Integration Points

This file is the LoongArch32 architecture module surface for consumers of `core::arch`/`stdarch`. Higher-level architecture module wiring can re-export these functions so target-specific Rust code can issue cache operations and CSR accesses while still using Rust const generics for immediate operands.

## Risks

These operations are unsafe because cache maintenance and CSR access can be privileged, platform-specific, or stateful. Incorrect immediates are guarded at compile time, but correct-range immediates can still refer to invalid or dangerous operations for a given runtime environment. The `extern "unadjusted"` intrinsic signatures must stay aligned with LLVM; a mismatch would be a backend or codegen correctness issue rather than ordinary Rust type safety.

## Test/Build Signals

Useful signals are target builds for LoongArch32 that type-check all four wrappers, compile-fail coverage for out-of-range immediates, and codegen checks that the wrappers lower to the intended `cacop`, `csrrd`, `csrwr`, and `csrxchg` instructions. Runtime tests are likely constrained by privilege level and hardware availability, so assembly/codegen validation is especially important.
