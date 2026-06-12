# Research: sources/rust/tests/codegen-llvm/repr/transparent.rs

## Purpose
This source is a focused `codegen-llvm` test for `repr(transparent)` ABI forwarding and aggregate classification. The leading/source comments frame the expected behavior as: This codegen test embeds assumptions about how certain "C" psABIs are handled so it doesn't apply to all architectures or even all OS For RISCV: see codegen/riscv-abi. Its compile flags deliberately shape optimization, target, sanitizer, or relocation behavior before FileCheck inspects the emitted LLVM IR or assembly.

## Important APIs/Data Structures
- Rust items under test: `Zst1`, `Zst2`, `F32`, `test_F32`, `Ptr`, `test_Ptr`, `WithZst`, `test_WithZst`, `WithZeroSizedArray`, `test_WithZeroSizedArray`, `Generic`, `test_Generic`, `GenericPlusZst`, `Bool`, `test_Gpz`, `LifetimePhantom`, `test_LifetimePhantom`, `UnitPhantom`, `Px`, `test_UnitPhantom`, `TwoZsts`, `test_TwoZsts`; plus 18 more.
- Data/type definitions: `Zst1`, `Zst2`, `F32`, `Ptr`, `WithZst`, `WithZeroSizedArray`, `Generic`, `GenericPlusZst`, `Bool`, `LifetimePhantom`, `UnitPhantom`, `Px`, `TwoZsts`, `Nested1`, `Nested2`, `f32x4`, `Vector`, `Mirror`; plus 5 more.
- Codegen-relevant item attributes observed:
- `#[repr(transparent)]`
- `#[no_mangle]`
- `#[repr(transparent)]`
- `#[no_mangle]`
- `#[repr(transparent)]`
- `#[no_mangle]`
- `#[repr(transparent)]`
- `#[no_mangle]`
- `#[repr(transparent)]`
- `#[no_mangle]`
- `#[repr(transparent)]`
- `#[repr(u8)]`
- Behavioral features exercised:
- contains diverging `loop {}` bodies to force signature emission without relying on normal returns.
- uses C ABI functions, binding the expected IR to target ABI classification rules.
- uses transparent wrappers whose ABI should match their single non-ZST field.
- exports stable symbol names for FileCheck matching.
- Export surface: 38 `pub` occurrence(s) and 17 `#[no_mangle]` symbol anchor(s), where present, give FileCheck stable names or ABI-visible signatures.

## Control Flow
- The file defines 17 function(s): `test_F32`, `test_Ptr`, `test_WithZst`, `test_WithZeroSizedArray`, `test_Generic`, `test_Gpz`, `test_LifetimePhantom`, `test_UnitPhantom`, `test_TwoZsts`, `test_Nested1`, `test_Nested2`, `test_Vector`, `test_Projection`, `test_EnumF32`; plus 3 more.
- Several bodies intentionally diverge with `loop {}` so the test can assert ABI/signature lowering independently of a concrete implementation return path.
- Control flow includes Rust branch or pattern constructs that are lowered into LLVM blocks and are checked through the surrounding IR expectations.
- The FileCheck rules focus on the emitted calls, returns, attributes, metadata, or assembly directives rather than on runtime assertions.

## Dependencies
- Compiletest directives and target constraints:
- `//@ compile-flags: -Copt-level=3 -C no-prepopulate-passes`
- `//@ ignore-riscv64 riscv64 has an i128 type used with test_Vector`
- `//@ ignore-s390x s390x with default march passes vector types per reference`
- `//@ ignore-loongarch64 see codegen/loongarch-abi for loongarch function call tests`
- Crate attributes:
- `#![crate_type = "lib"]`
- `#![feature(repr_simd, transparent_unions, arm_target_feature, mips_target_feature)]`
- Imports and external crates:
- `use std::marker::PhantomData;`

## Integration Points
- Integrated with Rust compiletest as a `tests/codegen-llvm` source; the emitted LLVM IR or assembly is matched by FileCheck-style comments in this file.
- Exercises the Rust-to-LLVM lowering boundary, especially symbol signatures, call ABI classification, attributes, metadata, target features, or sanitizer hooks implied by the file name and directives.
- FileCheck surface includes 17 check/comment assertion line(s), covering: `defined-value attributes`.

## Risks
- Target-specific expectations can fail when LLVM changes ABI spelling, object format directives, or default target features.
- Attribute checks encode subtle validity constraints; over-emitting an attribute can become unsound even if the IR still compiles.
- Transparent representation checks are ABI-sensitive and can differ for aggregates, ZST fields, vector types, and platform calling conventions.

## Test/Build Signals
- Source size: 221 line(s).
- Test directives: 4 `//@` directive line(s).
- Compile flags observed:
- `//@ compile-flags: -Copt-level=3 -C no-prepopulate-passes`
- Availability gates observed:
- `//@ ignore-riscv64 riscv64 has an i128 type used with test_Vector`
- `//@ ignore-s390x s390x with default march passes vector types per reference`
- `//@ ignore-loongarch64 see codegen/loongarch-abi for loongarch function call tests`
- FileCheck/assertion comments: 17 relevant line(s); these are the primary regression signal for this codegen test.
- No runtime execution signal is expected unless the directives say otherwise; success is normally compile plus exact IR/assembly matching.
