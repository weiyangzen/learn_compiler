# Research: sources/rust/library/stdarch/crates/core_arch/src/aarch64/mte.rs

## Purpose
This file implements unstable AArch64 Memory Tagging Extension (MTE) intrinsics exposed through `core_arch::aarch64`.

## Important APIs/Data Structures
- LLVM intrinsic declarations under `unsafe extern "unadjusted"`: `llvm.aarch64.irg`, `gmi`, `ldg`, `stg`, `addg`, and `subp`.
- Public unstable functions:
  - `__arm_mte_create_random_tag`
  - `__arm_mte_increment_tag`
  - `__arm_mte_exclude_tag`
  - `__arm_mte_set_tag`
  - `__arm_mte_get_tag`
  - `__arm_mte_ptrdiff`
- All public functions are `unsafe`, `#[inline]`, and `#[target_feature(enable = "mte")]`.

## Control Flow
Each public wrapper casts typed pointers to `*const ()`, calls the corresponding LLVM intrinsic, and casts the result back where needed. `__arm_mte_increment_tag` passes a const generic offset to `addg_`; `__arm_mte_set_tag` passes the same pointer as both tag source and address-to-tag; `__arm_mte_ptrdiff` returns the `subp` result directly.

## Dependencies
The file depends on LLVM AArch64 MTE intrinsic lowering, target support for the `mte` feature, and the unstable Rust feature `stdarch_aarch64_mte`. Tests depend on `stdarch_test::assert_instr`.

## Integration Points
`aarch64/mod.rs` imports and re-exports this module. Runtime feature detection for `"mte"` appears in `std_detect/tests/cpu-detection.rs` for Linux AArch64, so consumers can gate use of these target-feature functions.

## Risks
All APIs are unsafe because logical tags can make pointers invalid until memory is correctly tagged, and `__arm_mte_set_tag` requires 16-byte alignment. Const generic `OFFSET` is documented as `[0, 15]` but not locally range-checked. LLVM intrinsic signatures and ABI `"unadjusted"` must remain correct. MSVC disassembly tooling lacks MTE support, so instruction tests are disabled there.

## Test/Build Signals
The nested test module wraps each generic public function in a concrete non-generic function and uses `assert_instr` for `irg`, `addg`, `gmi`, `stg`, `ldg`, and `subp` outside MSVC. AArch64 target builds and docs validate API exposure; optimized non-MSVC tests validate instruction emission when assertion tests are enabled.
