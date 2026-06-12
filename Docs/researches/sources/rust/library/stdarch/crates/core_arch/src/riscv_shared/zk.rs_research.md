# Research: sources/rust/library/stdarch/crates/core_arch/src/riscv_shared/zk.rs

## Purpose
This file implements RISC-V scalar cryptography intrinsics shared by RV32 and RV64. It covers crossbar permutation, SHA-256 transforms, SM4 round/key-schedule helpers, and SM3 transforms.

## Important APIs/Data Structures
- Shared LLVM bindings include `sm4ed`, `sm4ks`, `sm3p0`, `sm3p1`, and SHA-256 transform builtins.
- Architecture-specific LLVM bindings provide `xperm8` and `xperm4` for RV32 and RV64.
- Public APIs:
  - `xperm8`, `xperm4`
  - `sha256sig0`, `sha256sig1`
  - `sha256sum0`, `sha256sum1`
  - `sm4ed<const BS: u8>`
  - `sm4ks<const BS: u8>`
  - `sm3p0`, `sm3p1`

## Control Flow
- `xperm8` and `xperm4` select the RV32 or RV64 LLVM intrinsic with `#[cfg(target_arch = ...)]`.
- SHA-256, SM3, and SM4 wrappers are direct calls to 32-bit LLVM builtins, casting `u32` through `i32`.
- `sm4ed` and `sm4ks` validate the byte-select const generic with `static_assert!(BS < 4)`.
- There are no software fallback implementations; each API expects the target feature to be available.

## Dependencies
- Depends on LLVM RISC-V cryptography intrinsic symbols via `unsafe extern "unadjusted"`.
- Uses `static_assert!` for SM4 byte-select validation.
- Test builds import `stdarch_test::assert_instr`.
- Target features include `zbkx`, `zknh`, `zksed`, and `zksh`.

## Integration Points
- Re-exported by `riscv_shared/mod.rs`.
- Complements RV32-only AES/SHA-512 wrappers in `riscv32/zk.rs` and RV64-only AES/SHA-512 wrappers in `riscv64/zk.rs`.
- The APIs expose instruction-level primitives suitable for higher-level SHA-2, SM3, and SM4 implementations.

## Risks
- Constant-time properties depend on hardware instruction semantics and correct backend lowering.
- Architecture-specific `xperm*` casts through signed integer types but must preserve raw XLEN bit patterns.
- SM4 immediate validation must remain strict because invalid byte selectors would be rejected or miscompiled by the backend.

## Test/Build Signals
- Active `assert_instr` markers cover all public functions in this file.
- No local value tests are present.
- Meaningful validation requires RV32 and RV64 builds with the relevant scalar crypto target features.
