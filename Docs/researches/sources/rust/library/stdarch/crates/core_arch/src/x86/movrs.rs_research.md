# Research: sources/rust/library/stdarch/crates/core_arch/src/x86/movrs.rs

## Purpose

This file exposes the MOVRS read-shared prefetch intrinsic for x86. The intrinsic hints that a cache line is likely to become read-shared by multiple processors.

## Important APIs/Data Structures

The single public API is `_m_prefetchrs(p: *const u8)`. It takes a raw pointer to the memory location whose cache line should be prefetched. The private LLVM binding is `prefetchrs`, linked to `llvm.x86.prefetchrs`.

## Control Flow

The wrapper is straight-line: `_m_prefetchrs` calls the LLVM intrinsic with the supplied pointer inside an unsafe block. The public function itself is safe because the documentation states the prefetch cannot change program behavior or trap on invalid pointers.

## Dependencies

This file depends only on the LLVM intrinsic declaration and test-only `stdarch_test::assert_instr`. It has no dependency on x86 SIMD vector types.

## Integration Points

`x86/mod.rs` reexports this module behind the unstable `movrs_target_feature` feature. The wrapper is marked `#[target_feature(enable = "movrs")]`, so callers need the MOVRS target feature available either statically or through guarded dispatch.

## Risks

The main semantic risk is documenting and preserving the safe wrapper contract around a raw pointer. If future hardware or compiler behavior made the intrinsic trap or dereference memory, safety would need reevaluation. Test instruction matching excludes Apple targets, indicating target-specific assembler or instruction-name differences may affect validation.

## Test/Build Signals

There is no local runtime test module. The only direct signal is `#[cfg_attr(all(test, not(target_vendor = "apple")), assert_instr(prefetchrst2))]`, which checks expected instruction emission in supported non-Apple test builds.
