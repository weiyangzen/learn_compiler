# Research: sources/rust/library/stdarch/crates/core_arch/src/amdgpu/mod.rs

## Purpose

This module exposes Rust wrappers for AMDGPU LLVM intrinsics. It maps GPU execution, synchronization, lane, wavefront, scheduling, permutation, and termination operations into the unstable `stdarch_amdgpu` API.

## Important APIs/Data Structures

- The `unsafe extern "unadjusted"` block declares LLVM intrinsic symbols such as `llvm.amdgcn.workitem.id.x`, `llvm.amdgcn.s.barrier`, `llvm.amdgcn.ballot`, `llvm.amdgcn.wave.reduce.*`, and `llvm.amdgcn.permlane*`.
- Work-item and dispatch APIs include `workitem_id_{x,y,z}`, `workgroup_id_{x,y,z}`, `groupstaticsize`, `dispatch_id`, `wavefrontsize`, `wave_id`, and `s_get_waveid_in_workgroup`.
- Synchronization and scheduling APIs include `s_barrier`, `s_barrier_signal`, `s_barrier_wait`, `s_get_barrier_state`, `wave_barrier`, `sched_barrier`, and `sched_group_barrier`.
- Lane and wave APIs include `mbcnt_lo`, `mbcnt_hi`, `ballot`, `inverse_ballot`, `wave_reduce_*`, `readfirstlane_*`, `readlane_*`, and `writelane_*`.
- Data movement/permutation APIs include `update_dpp`, `ds_permute`, `ds_bpermute`, `perm`, `permlane16_u32`, `permlanex16_u32`, `permlane64_u32`, variable-lane variants, and swap variants returning `(u32, u32)`.

## Control Flow

Most public functions are thin inline wrappers that forward directly to a corresponding LLVM intrinsic. Some wrappers enforce const-generic constraints using `static_assert!` or `static_assert_uimm_bits!` before calling the intrinsic. Functions with target or execution constraints are marked `unsafe`; wrappers for intrinsic calls declared `safe` are safe Rust functions. Diverging APIs such as `s_sethalt` and `endpgm` return `!`.

## Dependencies

The module depends on LLVM AMDGCN intrinsic names matching Rust link names. Documentation pulls in `intrinsic_is_convergent.md` for convergent operations. It relies on crate macros such as `static_assert!` and `static_assert_uimm_bits!` for const validation.

## Integration Points

This is the AMDGPU architecture module surface for `core_arch`. It integrates directly with LLVM code generation rather than with Rust implementations. The wrappers are unstable under `stdarch_amdgpu` issue `149988`, and users rely on these functions when compiling for AMDGPU targets that support the underlying instructions.

## Risks

- Uniformity and convergence requirements are semantic, not always enforced by types; misuse can cause undefined behavior on GPU hardware.
- Const arguments such as barrier type, scheduler mask, strategy, DPP controls, and halt value must stay within documented ranges.
- Some intrinsics are generation-specific (`gfx10`, `gfx11`, `gfx12`, `gfx950` comments), so target availability matters.
- Thin wrappers mean any LLVM intrinsic signature drift immediately affects this API.

## Test/Build Signals

The file contains a `#[cfg(test)] mod tests` section near the end. Build success is a strong signal that every declared LLVM intrinsic has a valid Rust ABI and wrapper signature for the active AMDGPU target. Runtime validation is inherently target-specific because most behavior depends on GPU execution state.
