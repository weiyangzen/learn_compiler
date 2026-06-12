# Research: sources/rust/library/stdarch/crates/core_arch/src/arm_shared/neon/table_lookup_tests.rs

## Purpose

`table_lookup_tests.rs` validates ARM NEON table lookup intrinsics: `vtbl`, `vtbx`, and AArch64-only `vqtbl`/`vqtbx` variants. It checks lane selection from one to four table registers and the distinction between zeroing out-of-range lookup (`tbl`) and preserving an extension vector (`tbx`).

## Important APIs and Data Structures

- `test_vtbl!` generates tests for table lookup intrinsics such as `vtbl1_s8`, `vtbl4_u8`, `vqtbl1q_p8`, and `vqtbl4q_s8`.
- `test_vtbx!` generates tests for table-extension lookup intrinsics such as `vtbx1_s8`, `vtbx4_p8`, `vqtbx1q_u8`, and `vqtbx4q_p8`.
- Table types include NEON aggregate structs from `mod.rs`, such as `int8x8x2_t`, `uint8x8x4_t`, `poly8x16x3_t`, and `int8x16x4_t`.
- Control/result vectors use portable SIMD byte vectors `i8x8`, `u8x8`, `i8x16`, and `u8x16`.
- Tests are gated to little-endian targets with `#[cfg(target_endian = "little")]` because array transmutation fixes a byte ordering assumption.

## Control Flow

The macros transmute literal byte arrays into the required NEON table tuple type and each control vector type. For each control vector, the test calls the selected intrinsic, transmutes the result back into the control vector shape, transmutes the expected literal into the same shape, and asserts equality.

For `vtbl` and `vqtbl`, control indices inside the table range select table bytes, while out-of-range indices yield zero. For `vtbx` and `vqtbx`, in-range indices select table bytes, while out-of-range indices preserve the corresponding lane from the supplied extension vector. The file first covers ARMv7/AArch64 shared 64-bit table forms, then adds AArch64-only 128-bit table and 128-bit result forms under `#[cfg(any(target_arch = "aarch64", target_arch = "arm64ec"))]`.

## Dependencies

Dependencies include the shared NEON module, target-specific architecture intrinsic exports, `crate::core_arch::simd::*`, `std::mem`, and `stdarch_test::simd_test`. Correctness depends on the tuple struct layouts defined in `neon/mod.rs` and on byte-level vector layout matching the architecture lookup semantics on little-endian targets.

## Integration Points

These tests are the main direct coverage for table aggregate types declared in `neon/mod.rs`. They exercise generated lookup intrinsics and validate how multi-register table arguments are represented in Rust. The AArch64-only section confirms that widened table variants remain available in the shared file while correctly excluded from 32-bit ARM builds.

## Risks

The tests rely heavily on `mem::transmute` from arrays into vector tuple structs; any layout mismatch affects both setup and assertions. Big-endian behavior is intentionally not tested here. Signed test cases use negative `i8` control values to represent high unsigned byte indices, so expected out-of-range behavior depends on raw byte interpretation rather than signed numeric meaning. Coverage is extensive across table sizes but still literal-case based.

## Test and Build Signals

Successful `neon` test runs on little-endian ARM and AArch64 indicate correct table tuple ABI layout, lookup range handling, and result lane ordering. AArch64 builds should also compile and run all `vqtbl`/`vqtbx` variants. Failures usually point to table aggregate layout, endian assumptions, target gating, or differences between zero-fill and extension-preserve semantics.
