# Research: sources/rust/library/stdarch/crates/core_arch/src/aarch64/prefetch.rs

## Purpose

This file exposes unstable AArch64 prefetch support for `core_arch`. It defines public constants for prefetch read/write intent and locality levels, then implements `_prefetch` as a thin wrapper around LLVM's `llvm.prefetch` intrinsic. The public API models cache prefetch as a hint: CPUs may use it to fetch data ahead of access or may treat it as a no-op.

## Important APIs and Data Structures

- `unsafe extern "unadjusted" { #[link_name = "llvm.prefetch"] fn prefetch(p: *const i8, rw: i32, loc: i32, ty: i32); }` is the low-level compiler intrinsic binding.
- `_PREFETCH_READ` and `_PREFETCH_WRITE` are public constants for the `RW` const-generic argument.
- `_PREFETCH_LOCALITY0`, `_PREFETCH_LOCALITY1`, `_PREFETCH_LOCALITY2`, and `_PREFETCH_LOCALITY3` are public constants for cache locality. Level 0 is streaming/non-temporal, and levels 1 through 3 map to progressively different cache targets.
- `pub unsafe fn _prefetch<const RW: i32, const LOCALITY: i32>(p: *const i8)` is the single public operation. It is unstable under `stdarch_aarch64_prefetch` with issue `117217`.

## Control Flow

`_prefetch` has no data-dependent runtime control flow. It validates `RW` as a one-bit unsigned immediate and `LOCALITY` as a two-bit unsigned immediate with `static_assert_uimm_bits!`, then calls the LLVM intrinsic with `ty = 1`, meaning data-cache prefetch. The pointer is passed through unchanged.

## Dependencies

- `stdarch_test::assert_instr` is imported only in tests to check generated assembly.
- `static_assert_uimm_bits!` is used implicitly from the surrounding stdarch macro environment to enforce const-generic immediate ranges.
- LLVM supplies the actual `llvm.prefetch` lowering.
- The documentation links to Arm prefetch documentation, but the implementation itself is coupled to LLVM's intrinsic rather than direct inline assembly or ACLE builtins.

## Integration Points

- The file contributes to the `core::arch::aarch64` intrinsic namespace as an unstable API.
- `#[rustc_legacy_const_generics(1, 2)]` preserves legacy call syntax for the `RW` and `LOCALITY` const arguments after the pointer argument.
- `#[cfg_attr(test, assert_instr(...))]` annotations map each supported `RW`/`LOCALITY` combination to expected `prfm` forms such as `pldl1strm`, `pldl3keep`, `pstl2keep`, and `pstl1keep`.
- A FIXME notes that this should eventually be replaced by standard ACLE `__pld`, `__pldx`, `__pli`, or `__plix` intrinsics.

## Risks

- The API is unsafe because the compiler intrinsic accepts a raw pointer. Although prefetch is a hint, callers still need to avoid relying on it for memory validity or synchronization semantics.
- The semantics depend on LLVM's mapping of `rw`, `loc`, and `ty` to AArch64 `prfm` variants. Backend changes could affect instruction selection.
- Immediate range checks allow only bit-width ranges, not semantic named constants. Values other than the exposed constants but within range can compile and map to backend-defined behavior.
- Because prefetch is permitted to be a no-op on hardware, tests can check code generation but not guarantee a performance effect.
- The unstable feature gate means callers and downstream code should expect possible API or naming changes.

## Test and Build Signals

- Eight `assert_instr` cases verify read/write combinations for four locality levels, expecting specific `prfm` assembly strings.
- There are no local runtime tests in this file; behavior is primarily a compile/codegen contract.
- I did not run tests for this research pass. A meaningful check would build stdarch tests for an AArch64 target and confirm the instruction assertions.
