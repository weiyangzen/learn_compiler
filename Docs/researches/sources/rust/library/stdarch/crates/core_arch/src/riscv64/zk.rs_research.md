# Research: sources/rust/library/stdarch/crates/core_arch/src/riscv64/zk.rs

## Purpose
This file implements RV64-only RISC-V scalar cryptography intrinsics. It wraps LLVM builtins and inline assembly for AES-64 rounds, AES key schedule helpers, inverse MixColumns, and SHA-512 transforms.

## Important APIs/Data Structures
- LLVM bindings include `llvm.riscv.aes64es`, `aes64esm`, `aes64ds`, `aes64dsm`, `aes64im`, and SHA-512 transform builtins.
- Public AES data-path APIs:
  - `aes64es`, `aes64esm`
  - `aes64ds`, `aes64dsm`
  - `aes64im`
- Public AES key-schedule APIs:
  - `aes64ks1i<const RNUM: u8>`
  - `aes64ks2`
- Public SHA-512 APIs:
  - `sha512sig0`, `sha512sig1`
  - `sha512sum0`, `sha512sum1`

## Control Flow
- Most wrappers cast `u64` operands to `i64`, call an LLVM intrinsic, and cast back to `u64`.
- `aes64ks1i` uses `static_assert!(RNUM <= 10)` and inline assembly with `.option arch, +zkne` to force the immediate key-schedule instruction.
- `aes64ks2` also uses inline assembly under `.option arch, +zkne`.
- Target features distinguish encryption (`zkne`), decryption (`zknd`), combined key schedule (`zkne_or_zknd`), and SHA-512 (`zknh`).

## Dependencies
- Depends on `crate::arch::asm` for key schedule instructions not represented as direct extern calls in this file.
- Depends on LLVM RISC-V intrinsic symbols through `unsafe extern "unadjusted"`.
- Uses `static_assert!` for the `RNUM` immediate range.
- Test instrumentation imports `stdarch_test::assert_instr`.

## Integration Points
- Re-exported by `riscv64/mod.rs` into `core::arch::riscv64`.
- Complements `riscv_shared/zk.rs`, which provides SHA-256, SM3/SM4, and cross-permutation intrinsics common to both RV32 and RV64.
- Provides instruction-level building blocks for AES and SHA-512 implementations on RV64.

## Risks
- Correct codegen relies on LLVM intrinsic lowering and inline assembly encodings staying synchronized with the RISC-V crypto extension.
- Key-schedule immediates must remain compile-time constants in the allowed range.
- Constant-time guarantees depend on hardware implementation and backend preserving the intended single instructions.

## Test/Build Signals
- Active `assert_instr` markers cover most LLVM-backed wrappers, including AES round and SHA-512 functions.
- `aes64ks1i` and `aes64ks2` do not carry active instruction assertions in this file, so build syntax is the primary signal for those inline-assembly paths.
- Cross-compilation with RV64 crypto target features is needed for meaningful validation.
