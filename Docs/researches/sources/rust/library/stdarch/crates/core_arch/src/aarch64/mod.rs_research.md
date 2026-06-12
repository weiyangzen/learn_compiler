# Research: sources/rust/library/stdarch/crates/core_arch/src/aarch64/mod.rs

## Purpose
This module is the public AArch64 intrinsic namespace for `core_arch`. It wires together submodules for MTE, random number, NEON, SVE/SVE2, prefetch, and shared ARM intrinsics.

## Important APIs/Data Structures
- Submodules: `mte`, `rand`, `neon`, conditionally `sve`, conditionally `sve2`, `prefetch`, and `test_support` under tests.
- Re-exports are annotated with stability attributes: stable NEON since 1.59, unstable MTE/RAND/SVE/prefetch feature gates.
- `cfg_attr` allows `aarch64_softfloat_neon` warnings for soft-float AArch64.
- Test import: `stdarch_test::assert_instr`.

## Control Flow
The file has compile-time module selection rather than runtime flow. SVE and SVE2 are compiled for `target_arch = "aarch64"` or docs, explicitly excluding Arm64EC. Other modules are available through the surrounding target module. Shared ARM intrinsics are re-exported from `super::arm_shared`.

## Dependencies
It depends on sibling modules and the parent `arm_shared` module. Test builds depend on `stdarch_test`. Documentation links point to Arm NEON references.

## Integration Points
This is the entry point consumers use for AArch64 intrinsics in `core::arch`. `mte.rs` in this work item is included and re-exported here under `stdarch_aarch64_mte`.

## Risks
Incorrect cfg gating can expose unsupported features on Arm64EC or hide APIs from docs. Stability annotations must remain aligned with Rust feature gates. Soft-float AArch64 handling intentionally allows a warning, so changes there can affect sound use of NEON intrinsics.

## Test/Build Signals
`core_arch` target builds validate that selected modules compile for each target. Documentation builds validate re-exports and stability annotations. Tests that use `assert_instr` validate instruction-level expectations for modules with test coverage.
