# Research: sources/rust/library/stdarch/crates/core_arch/src/loongarch_shared/mod.rs

## Purpose

This file defines LoongArch intrinsics shared across LoongArch targets rather than only LoongArch64. It provides wrappers for stable counter reads, 32-bit CRC operations, barriers, floating-point control/status register moves, IO-CSR access, breakpoint/syscall/config instructions, and approximate reciprocal/reciprocal-square-root floating operations.

## Important APIs/Data Structures

- Time reads:
  - `rdtimel_w() -> (i32, isize)` for the lower 32-bit stable counter and counter ID.
  - `rdtimeh_w() -> (i32, isize)` for the upper 32-bit stable counter and counter ID.
- CRC wrappers:
  - IEEE polynomial: `crc_w_b_w`, `crc_w_h_w`, `crc_w_w_w`.
  - Castagnoli polynomial: `crcc_w_b_w`, `crcc_w_h_w`, `crcc_w_w_w`.
- Barriers: `dbar<const IMM15>()` and `ibar<const IMM15>()`.
- FCSR access: unsafe `movgr2fcsr<const IMM2>(a)` and safe `movfcsr2gr<const IMM2>()`.
- IO-CSR access: unsafe `iocsrrd_b`, `iocsrrd_h`, `iocsrrd_w`, `iocsrwr_b`, `iocsrwr_h`, and `iocsrwr_w`.
- Control/trap/config: unsafe `brk<const IMM15>()`, safe `cpucfg(a)`, and unsafe `syscall<const IMM15>()`.
- Floating approximation APIs with `#[target_feature(enable = "frecipe")]`: `frecipe_s`, `frecipe_d`, `frsqrte_s`, and `frsqrte_d`.

All public APIs are unstable under `stdarch_loongarch`.

## Control Flow

The timing functions emit inline assembly and return register outputs. The remaining functions are thin wrappers over LLVM intrinsic declarations. Const-generic instruction immediates are checked first, then the wrapper calls the linked intrinsic. The floating approximation functions are target-feature-gated but otherwise direct calls.

## Dependencies

- Uses `crate::arch::asm` for `rdtimel.w` and `rdtimeh.w`.
- Declares LLVM LoongArch intrinsics via `#[link_name]` in `unsafe extern "unadjusted"`.
- Uses `static_assert_uimm_bits!` for 2-bit and 15-bit immediate validation.
- Uses the `frecipe` target feature for reciprocal approximation APIs.

## Integration Points

- Complements `loongarch64/mod.rs` by providing shared LoongArch wrappers for non-64-bit-specific instruction forms.
- Exposes common scalar intrinsics likely re-exported by architecture-specific modules elsewhere in the crate.
- Immediate assertion macros connect this module to the central macro utility file.
- Low-level system-facing wrappers integrate Rust intrinsic calls with LLVM's LoongArch backend.

## Risks

- Unsafe functions can affect processor state, privileged resources, exception flow, or memory ordering.
- Safe functions such as barriers and FCSR reads still map to architecture instructions; misuse may be logical rather than memory-unsafe.
- Link names and signatures must exactly match LLVM's intrinsic contracts.
- `frecipe` APIs must only be called when the target feature is available; the attribute controls codegen but callers still need correct feature use.
- Immediate bounds are critical and are enforced at compile time.

## Test/Build Signals

- Build success requires LLVM backend support for all declared LoongArch intrinsic names.
- Assembly tests can verify that wrappers lower to expected instruction mnemonics and preserve immediates.
- Compile-fail tests should cover invalid const immediates.
- Runtime tests for IO-CSR, breakpoint, syscall, and barrier behavior are platform-sensitive and may require privileged or controlled environments.
