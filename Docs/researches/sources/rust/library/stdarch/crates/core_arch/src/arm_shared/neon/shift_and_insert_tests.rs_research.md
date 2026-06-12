# Research: sources/rust/library/stdarch/crates/core_arch/src/arm_shared/neon/shift_and_insert_tests.rs

## Purpose

`shift_and_insert_tests.rs` validates ARM NEON shift-and-insert intrinsics: `vsli[_q]_n_*` for shift-left insert and `vsri[_q]_n_*` for shift-right insert. It covers signed, unsigned, and polynomial 8-, 16-, 32-, and 64-bit vector element families where tests are enabled.

## Important APIs and Data Structures

- `test_vsli!` generates tests for `vsli_n_*` and `vsliq_n_*` intrinsics with a const generic shift amount.
- `test_vsri!` generates tests for `vsri_n_*` and `vsriq_n_*` intrinsics with a const generic shift amount.
- Inputs and expected values are represented as scalar arrays, then converted to NEON vector types with `transmute`.
- Portable scalar types `i8/i16/i32/i64` and `u8/u16/u32/u64` are used to compute bit masks and expected lane values.
- Polynomial `p8` and `p16` cases are tested through signed integer backing types; `p64` cases are present but commented out.

## Control Flow

Each generated test creates source arrays `a` and `b`, computes a lane-wise expected result with scalar bit arithmetic, transmutes both arrays into the intrinsic vector argument types, calls the target intrinsic with the const shift amount, transmutes the vector result back to an array, and asserts equality.

For `vsli`, expected lanes preserve the low `n` bits from `a` and insert `b << n` into the remaining bits. For `vsri`, expected lanes preserve the high-bit region from `a` and insert the shifted-right `b` bits into the low region. The macro expansion keeps all cases structurally identical across scalar widths and signedness.

## Dependencies

The file depends on the shared NEON module, architecture-specific `arm` or `aarch64` intrinsic exports, `crate::core_arch::simd::*`, `std::mem::transmute`, and `stdarch_test::simd_test`. It also depends on const-generic immediate operands accepted by the generated NEON intrinsic signatures.

## Integration Points

These tests are included by both ARM and AArch64 NEON test modules. They specifically exercise generated immediate-shift intrinsics whose correctness depends on both Rust const generic bounds and LLVM/architecture lowering. The tests complement broader bitwise checks in `neon/mod.rs` by focusing on insert semantics rather than ordinary shifts or masks.

## Risks

Signed right-shift behavior and mask construction must match the NEON instruction semantics for the chosen test values. The tests use `transmute`, so vector and array layout assumptions are part of the test mechanism. The commented `p64` tests indicate either unsupported or unresolved coverage for polynomial 64-bit shift insert variants. Only one shift amount per element width is used, so boundary values such as shift-by-1 or maximum legal shift are not fully covered here.

## Test and Build Signals

Successful `#[simd_test(enable = "neon")]` execution indicates that const-generic immediate intrinsics are callable and produce the expected lane-level bit insertion for representative inputs. Compile failures usually indicate missing intrinsic variants, changed const generic signatures, or type layout issues. Assertion failures signal mask, shift direction, sign behavior, or lane-order regressions.
