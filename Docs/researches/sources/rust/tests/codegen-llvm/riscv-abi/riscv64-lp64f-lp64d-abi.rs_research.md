# Research: sources/rust/tests/codegen-llvm/riscv-abi/riscv64-lp64f-lp64d-abi.rs

## Purpose
This source is a focused `codegen-llvm` test for RISC-V ABI lowering and calling convention details. Its compile flags deliberately shape optimization, target, sanitizer, or relocation behavior before FileCheck inspects the emitted LLVM IR or assembly.

## Important APIs/Data Structures
- Rust items under test: `f_fpr_tracking`, `Float`, `FloatFloat`, `f_float_s_arg`, `f_ret_float_s`, `f_float_float_s_arg`, `f_ret_float_float_s`, `f_float_float_s_arg_insufficient_fprs`, `FloatInt8`, `FloatUInt8`, `FloatInt32`, `FloatInt64`, `f_float_int8_s_arg`, `f_ret_float_int8_s`, `f_float_int32_s_arg`, `f_ret_float_int32_s`, `f_float_uint8_s_arg`, `f_ret_float_uint8_s`, `f_float_int64_s_arg`, `f_ret_float_int64_s`, `f_float_int8_s_arg_insufficient_gprs`, `f_struct_float_int8_insufficient_fprs`; plus 23 more.
- Data/type definitions: `Float`, `FloatFloat`, `FloatInt8`, `FloatUInt8`, `FloatInt32`, `FloatInt64`, `FloatArr1`, `FloatArr2`, `Tricky1`, `FloatArr2Tricky1`, `EmptyStruct`, `FloatArr2Tricky2`, `IntFloatInt`, `CharCharFloat`, `FloatU`.
- Codegen-relevant item attributes observed:
- `#[no_mangle]`
- `#[repr(C)]`
- `#[repr(C)]`
- `#[no_mangle]`
- `#[no_mangle]`
- `#[no_mangle]`
- `#[no_mangle]`
- `#[no_mangle]`
- `#[repr(C)]`
- `#[repr(C)]`
- `#[repr(C)]`
- `#[repr(C)]`
- Behavioral features exercised:
- uses `unsafe` blocks or unsafe attributes, so it exercises codegen paths where LLVM attributes must remain sound despite operations Rust cannot fully check.
- uses C ABI functions, binding the expected IR to target ABI classification rules.
- exports stable symbol names for FileCheck matching.
- Export surface: 45 `pub` occurrence(s) and 30 `#[no_mangle]` symbol anchor(s), where present, give FileCheck stable names or ABI-visible signatures.

## Control Flow
- The file defines 30 function(s): `f_fpr_tracking`, `f_float_s_arg`, `f_ret_float_s`, `f_float_float_s_arg`, `f_ret_float_float_s`, `f_float_float_s_arg_insufficient_fprs`, `f_float_int8_s_arg`, `f_ret_float_int8_s`, `f_float_int32_s_arg`, `f_ret_float_int32_s`, `f_float_uint8_s_arg`, `f_ret_float_uint8_s`, `f_float_int64_s_arg`, `f_ret_float_int64_s`; plus 16 more.
- Unsafe blocks/attributes create the exact operations under test, such as raw pointer access, ABI-sensitive calls, sanitizer suppression, or naked assembly.
- The FileCheck rules focus on the emitted calls, returns, attributes, metadata, or assembly directives rather than on runtime assertions.

## Dependencies
- Compiletest directives and target constraints:
- `//@ add-minicore`
- `//@ compile-flags: -Copt-level=3 -C no-prepopulate-passes --target riscv64gc-unknown-linux-gnu`
- `//@ needs-llvm-components: riscv`
- Crate attributes:
- `#![feature(no_core, lang_items)]`
- `#![crate_type = "lib"]`
- `#![no_std]`
- `#![no_core]`
- Imports and external crates:
- `extern crate minicore;`
- `use minicore::*;`

## Integration Points
- Integrated with Rust compiletest as a `tests/codegen-llvm` source; the emitted LLVM IR or assembly is matched by FileCheck-style comments in this file.
- Exercises the Rust-to-LLVM lowering boundary, especially symbol signatures, call ABI classification, attributes, metadata, target features, or sanitizer hooks implied by the file name and directives.
- FileCheck surface includes 30 check/comment assertion line(s), covering: `defined-value attributes`, `return instruction shape`.

## Risks
- Target-specific expectations can fail when LLVM changes ABI spelling, object format directives, or default target features.
- Attribute checks encode subtle validity constraints; over-emitting an attribute can become unsound even if the IR still compiles.

## Test/Build Signals
- Source size: 283 line(s).
- Test directives: 3 `//@` directive line(s).
- Compile flags observed:
- `//@ compile-flags: -Copt-level=3 -C no-prepopulate-passes --target riscv64gc-unknown-linux-gnu`
- Availability gates observed:
- `//@ needs-llvm-components: riscv`
- FileCheck/assertion comments: 30 relevant line(s); these are the primary regression signal for this codegen test.
- No runtime execution signal is expected unless the directives say otherwise; success is normally compile plus exact IR/assembly matching.
