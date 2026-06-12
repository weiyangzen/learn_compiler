# Research: sources/rust/library/stdarch/crates/core_arch/src/mips/mod.rs

## Purpose

This file is the MIPS architecture module entry point for `core_arch`. It conditionally exposes MIPS SIMD Architecture support when the `fp64` target feature is enabled and defines a wrapper for the MIPS `BREAK` trap instruction.

## Important APIs/Data Structures

- Conditional module `msa`: compiled only under `#[cfg(target_feature = "fp64")]`.
- Conditional re-export `pub use self::msa::*`, unstable under `stdarch_mips`.
- Test-only import `stdarch_test::assert_instr`.
- `unsafe fn break_() -> !`: public unstable MIPS intrinsic that represents the `BREAK` trap instruction and never returns. In Rust implementation it calls `crate::intrinsics::abort()`.

## Control Flow

At compile time, `msa` is included and re-exported only for `fp64` targets. This avoids an LLVM failure noted by the source comment for non-`fp64` builds.

At runtime, `break_` immediately aborts through `crate::intrinsics::abort()`. Its return type `!` marks it as diverging.

## Dependencies

- Depends on the target configuration flag `target_feature = "fp64"` for MSA module inclusion.
- Depends on `crate::intrinsics::abort` for the `break_` implementation.
- In test builds, depends on `stdarch_test::assert_instr` and asserts lowering to `break`.
- Uses the unstable feature gate `stdarch_mips`.

## Integration Points

- Provides the public MIPS namespace for `core_arch`.
- Re-exports the `msa` module only when building for supported floating-point ABI/features.
- `break_` integrates with architecture instruction testing through `#[cfg_attr(test, assert_instr(break))]`, connecting a Rust abort intrinsic to expected MIPS assembly output.

## Risks

- The MSA module is intentionally excluded for non-`fp64` targets because merely building it can fail in LLVM.
- `break_` is unsafe and diverging; callers must treat it as a deliberate trap/abort path.
- The implementation relies on codegen recognizing `abort()` as the desired `BREAK` instruction under the assertion test.

## Test/Build Signals

- On `fp64` targets, build should include and re-export MSA APIs.
- On non-`fp64` targets, build should skip MSA and avoid the documented LLVM failure.
- Test builds should verify `break_` emits the `break` instruction through `assert_instr(break)`.
