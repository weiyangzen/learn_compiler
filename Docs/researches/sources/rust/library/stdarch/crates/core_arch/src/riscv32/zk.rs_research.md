# Research: sources/rust/library/stdarch/crates/core_arch/src/riscv32/zk.rs

## Purpose
This file implements RV32-only RISC-V scalar cryptography and bit-manipulation intrinsics. It wraps LLVM RISC-V builtins for AES-32 rounds, bit `zip`/`unzip`, and split 32-bit halves of SHA-512 transforms.

## Important APIs/Data Structures
- LLVM bindings include `llvm.riscv.aes32esi`, `aes32esmi`, `aes32dsi`, `aes32dsmi`, `zip.i32`, `unzip.i32`, and the RV32 SHA-512 half-transform builtins.
- Public AES APIs:
  - `aes32esi<const BS: u8>`
  - `aes32esmi<const BS: u8>`
  - `aes32dsi<const BS: u8>`
  - `aes32dsmi<const BS: u8>`
- Public bit shuffle APIs:
  - `zip`
  - `unzip`
- Public SHA-512 APIs:
  - `sha512sig0h`, `sha512sig0l`
  - `sha512sig1h`, `sha512sig1l`
  - `sha512sum0r`, `sha512sum1r`

## Control Flow
- Each wrapper is a thin call to an LLVM intrinsic, converting `u32` inputs to `i32` and casting the result back to `u32`.
- AES wrappers use const generic `BS` and `static_assert!(BS < 4)` to enforce byte-select immediates.
- Target features partition the API: AES encryption uses `zkne`, AES decryption uses `zknd`, `zip`/`unzip` use `zbkb`, and SHA-512 helpers use `zknh`.

## Dependencies
- Depends on LLVM RISC-V intrinsic names exposed via `unsafe extern "unadjusted"`.
- Uses `static_assert!` for immediate validation.
- Test instrumentation imports `stdarch_test::assert_instr`; some assertions are commented with a note referencing issue `#1464`.
- Stability is under `#[unstable(feature = "riscv_ext_intrinsics", issue = "114544")]`.

## Integration Points
- Re-exported by `riscv32/mod.rs` into `core::arch::riscv32`.
- Complements shared cryptography APIs in `riscv_shared/zk.rs`; RV32 keeps special 32-bit AES and SHA-512 split operations here.
- The APIs expose instruction-level primitives expected by cryptographic implementations that build complete AES and SHA-2 rounds.

## Risks
- Constant-time behavior is promised by the ISA documentation, but the wrapper relies on correct hardware and backend lowering.
- Several `assert_instr` annotations are disabled, reducing codegen regression coverage for those functions.
- Const generic immediate validation is essential; relaxing it would permit invalid byte selectors.

## Test/Build Signals
- `unzip` and `sha512sig1l` have active `assert_instr` markers; several other assertions are commented out pending backend/test support.
- The file has no local value tests.
- Cross-compilation for RV32 with the relevant `zk*` and `zbkb` features is the main build signal.
