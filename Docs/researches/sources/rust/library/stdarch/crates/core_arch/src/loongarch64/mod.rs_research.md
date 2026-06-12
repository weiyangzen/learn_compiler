# Research: sources/rust/library/stdarch/crates/core_arch/src/loongarch64/mod.rs

## Purpose

This file is the LoongArch64 architecture module entry point for `core_arch`. It wires in the LASX, LSX, and SIMD helper submodules, re-exports the public LASX/LSX intrinsic surfaces, and defines scalar LoongArch64-only intrinsics for timing, CRC, cache, CSR, IO-CSR, assertion, and page-table operations.

## Important APIs/Data Structures

- Submodules: `lasx`, `lsx`, and `simd`.
- Re-exports: `self::lasx::*` and `self::lsx::*`, both gated by unstable `stdarch_loongarch`.
- `rdtime_d() -> (i64, isize)`: inline assembly wrapper for `rdtime.d`, returning a 64-bit stable counter and counter ID.
- LLVM intrinsic declarations in an `unsafe extern "unadjusted"` block:
  - CRC: `__crc_w_d_w`, `__crcc_w_d_w`.
  - Cache/CSR: `__cacop`, `__csrrd`, `__csrwr`, `__csrxchg`.
  - IO-CSR: `__iocsrrd_d`, `__iocsrwr_d`.
  - Assertion and page-table helpers: `__asrtle`, `__asrtgt`, `__lddir`, `__ldpte`.
- Public wrappers: `crc_w_d_w`, `crcc_w_d_w`, `cacop`, `csrrd`, `csrwr`, `csrxchg`, `iocsrrd_d`, `iocsrwr_d`, `asrtle`, `asrtgt`, `lddir`, and `ldpte`.

Const-generic immediates are validated with `static_assert_uimm_bits!` or `static_assert_simm_bits!`.

## Control Flow

The module-level control flow is direct and wrapper-oriented:

1. Import architecture-specific submodules and re-export LASX/LSX APIs.
2. `rdtime_d` emits inline assembly with two output registers and returns the tuple.
3. Most public functions validate const immediates where applicable.
4. Each wrapper calls the corresponding LLVM intrinsic inside an unsafe block or unsafe function body.

There are no loops, dispatch tables, or runtime feature checks in this file.

## Dependencies

- Uses `crate::arch::asm` for inline assembly.
- Uses crate-level immediate assertion macros from `macros.rs`.
- Depends on LLVM LoongArch intrinsic names through `#[link_name = "..."]`.
- Depends on local `lasx`, `lsx`, and `simd` modules for the vector intrinsic surface.

## Integration Points

- Acts as the public `core_arch` LoongArch64 namespace.
- Shares the LoongArch unstable feature gate with `loongarch_shared`.
- Exposes 64-bit-only variants that complement shared 32-bit LoongArch wrappers.
- `simd` is not re-exported directly; it is an internal helper module used by LSX/LASX implementation code.

## Risks

- Many functions are unsafe because they manipulate CSRs, IO-CSRs, cache operations, page-table state, or trap/assertion instructions.
- Correct immediate width is required by the target instructions; const assertions catch out-of-range immediates at compile time.
- The `extern "unadjusted"` and `link_name` contracts must match LLVM exactly.
- `rdtime_d` relies on inline assembly register constraints and `readonly, nostack` options being valid for the instruction.
- Documentation contains misspellings of "assertion", but this does not affect behavior.

## Test/Build Signals

- Build success depends on target support for LoongArch LLVM intrinsics and inline assembly.
- Const-generic wrappers should be tested with valid and invalid immediates to confirm compile-time diagnostics.
- Runtime tests for CSR/cache/page-table wrappers may be privileged or platform-sensitive; compile-only or assembly assertion tests may be safer for some functions.
