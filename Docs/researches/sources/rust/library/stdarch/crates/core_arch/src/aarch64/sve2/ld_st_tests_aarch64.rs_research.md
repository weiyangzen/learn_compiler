# Research: sources/rust/library/stdarch/crates/core_arch/src/aarch64/sve2/ld_st_tests_aarch64.rs

## Purpose

This generated test file validates AArch64 SVE2 load/store intrinsics, especially non-temporal gather loads and scatter stores across signed, unsigned, and floating-point element types. It is included only as a test module from `sve2/mod.rs`, so its job is not to expose APIs but to exercise the generated SVE2 intrinsic surface against concrete memory layouts and vector predicates.

## Important APIs/Data Structures

- `F32_DATA`, `F64_DATA`, `I8_DATA`, `I16_DATA`, `I32_DATA`, `I64_DATA`, `U8_DATA`, `U16_DATA`, `U32_DATA`, and `U64_DATA` are `LazyLock` static arrays sized to several vector-length maxima. They provide deterministic input ranges for contiguous, gathered, and scattered memory tests.
- `assert_vector_matches_*` helper functions compare SVE vectors under the first-fault register mask returned by `svrdffr()`. They use `svptest_first`, `svcmpne_*`, and `svptest_any` to ensure all defined lanes match expected values.
- Test functions are annotated with `#[simd_test(enable = "sve,sve2")]`, making SVE and SVE2 target features explicit.
- The tested APIs include families such as `svldnt1_gather_*`, `svstnt1_scatter_*`, `svld1_*`, `svst1_*`, `svptrue_b*`, `svindex_*`, and conversion/index helper intrinsics from `super::*`.

## Control Flow

The file begins by building reusable static data and vector assertion helpers. Each generated test allocates or references storage, builds vector indices with `svindex_*`, writes data with an SVE2 store intrinsic, optionally checks the scalar storage side effects, resets first-fault state with `svsetffr()`, loads data back with the paired load intrinsic, and compares the loaded vector with an expected vector. The tests are independent and deliberately repetitive so each intrinsic signature receives direct coverage.

## Dependencies

The file imports `super::*`, which resolves to the SVE2 module and inherited SVE symbols. It depends on `std::sync::LazyLock`, `Vec`, `Box`, and conversion traits for constructing deterministic fixtures. It depends on `stdarch_test::simd_test` for feature-gated SIMD test execution and on many generated SVE/SVE2 intrinsic wrappers supplied by sibling generated modules.

## Integration Points

`sve2/mod.rs` includes this file under `#[cfg(test)]` with `#[path = "ld_st_tests_aarch64.rs"] mod ld_st_tests;`. The tests therefore compile with the SVE2 module's imports and validate that the public re-exported generated SVE2 intrinsics lower correctly. The generated-file header points maintainers to `crates/stdarch-gen-arm/spec/sve` and the `stdarch-gen-arm` regeneration command, so this file integrates with the upstream generator rather than being hand-maintained.

## Risks

- Because the file is generated, hand edits are likely to be overwritten and may diverge from generator expectations.
- The tests rely on SVE first-fault register semantics and active-lane predicates; incorrect predicate width or missing `svsetffr()` calls can hide or misreport lane failures.
- Pointer casts and unsafe loads/stores require storage arrays to be large enough for every index pattern and vector length supported by the target.
- Tests are target-specific and require hardware or emulation with both `sve` and `sve2`; they will not exercise on ordinary non-AArch64 hosts.

## Test/Build Signals

The direct test signal is the large set of `#[simd_test(enable = "sve,sve2")]` functions. Successful compilation also verifies generated intrinsic names, target-feature gating, and vector type availability. Runtime success checks scalar scatter side effects and vector equality for defined lanes.
