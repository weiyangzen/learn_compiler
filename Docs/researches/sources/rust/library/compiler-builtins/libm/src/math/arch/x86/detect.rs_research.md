# Research: sources/rust/library/compiler-builtins/libm/src/math/arch/x86/detect.rs

## Purpose

Provides cached runtime x86 CPU feature detection for architecture-specific math paths.

## Important APIs/Data Structures

`cpu_flags` unique masks, `get_cpu_features() -> Flags`, and `load_x86_features()` translating CPUID/XGETBV results.

## Control Flow

The loader queries CPUID leaves, extracts vendor and feature bits, checks OSXSAVE/XCR0 before enabling AVX/FMA/AVX512-dependent flags, adds AMD/Hygon FMA4, and caches the resulting flags atomically.

## Dependencies

Depends on `core::arch::x86/x86_64` CPUID intrinsics and `crate::support::feature_detect` cache/mask helpers.

## Integration Points

Used by `arch/x86/fma.rs` to select FMA, FMA4, or generic fallback once per process.

## Risks

OS support for vector register state is as important as CPU bits; SGX deliberately returns empty flags; stale feature mapping affects dispatch safety.

## Test/Build Signals

Local test `check_matches_std` compares supported flags with `std::is_x86_feature_detected!` where std has names.
