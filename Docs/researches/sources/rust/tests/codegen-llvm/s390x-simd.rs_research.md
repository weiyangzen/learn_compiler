# Research: sources/rust/tests/codegen-llvm/s390x-simd.rs

## Purpose
This source is a focused `codegen-llvm` test for Rust LLVM codegen behavior for `s390x simd`. The leading/source comments frame the expected behavior as: ! test that s390x vector types are passed using `PassMode::Direct` ! see also https://github.com/rust-lang/rust/issues/135744. Its compile flags deliberately shape optimization, target, sanitizer, or relocation behavior before FileCheck inspects the emitted LLVM IR or assembly.

## Important APIs/Data Structures
- Rust items under test: `i8x16`, `i16x8`, `i32x4`, `i64x2`, `f32x4`, `f64x2`, `simd_ge`, `simd_select`, `simd_max`, `max_i8x16`, `max_i16x8`, `max_i32x4`, `max_i64x2`, `choose_f32x4`, `choose_f64x2`, `Wrapper`, `max_wrapper_i8x16`, `max_wrapper_i64x2`, `choose_wrapper_f64x2`.
- Data/type definitions: `i8x16`, `i16x8`, `i32x4`, `i64x2`, `f32x4`, `f64x2`, `Wrapper`.
- Codegen-relevant item attributes observed:
- `#[repr(simd)]`
- `#[repr(simd)]`
- `#[repr(simd)]`
- `#[repr(simd)]`
- `#[repr(simd)]`
- `#[repr(simd)]`
- `#[inline(always)]`
- `#[no_mangle]`
- `#[target_feature(enable = "vector")]`
- `#[no_mangle]`
- `#[target_feature(enable = "vector")]`
- `#[no_mangle]`
- Behavioral features exercised:
- uses `unsafe` blocks or unsafe attributes, so it exercises codegen paths where LLVM attributes must remain sound despite operations Rust cannot fully check.
- uses C ABI functions, binding the expected IR to target ABI classification rules.
- exports stable symbol names for FileCheck matching.
- Export surface: 9 `pub` occurrence(s) and 9 `#[no_mangle]` symbol anchor(s), where present, give FileCheck stable names or ABI-visible signatures.

## Control Flow
- The file defines 12 function(s): `simd_ge`, `simd_select`, `simd_max`, `max_i8x16`, `max_i16x8`, `max_i32x4`, `max_i64x2`, `choose_f32x4`, `choose_f64x2`, `max_wrapper_i8x16`, `max_wrapper_i64x2`, `choose_wrapper_f64x2`.
- Control flow includes Rust branch or pattern constructs that are lowered into LLVM blocks and are checked through the surrounding IR expectations.
- Unsafe blocks/attributes create the exact operations under test, such as raw pointer access, ABI-sensitive calls, sanitizer suppression, or naked assembly.
- The FileCheck rules focus on the emitted calls, returns, attributes, metadata, or assembly directives rather than on runtime assertions.

## Dependencies
- Compiletest directives and target constraints:
- `//@ add-minicore`
- `//@ compile-flags: --target s390x-unknown-linux-gnu -Copt-level=3`
- `//@ needs-llvm-components: systemz`
- Crate attributes:
- `#![crate_type = "rlib"]`
- `#![feature(no_core, asm_experimental_arch)]`
- `#![feature(simd_ffi, intrinsics, repr_simd)]`
- `#![no_core]`
- Imports and external crates:
- `extern crate minicore;`
- `use minicore::*;`

## Integration Points
- Integrated with Rust compiletest as a `tests/codegen-llvm` source; the emitted LLVM IR or assembly is matched by FileCheck-style comments in this file.
- Exercises the Rust-to-LLVM lowering boundary, especially symbol signatures, call ABI classification, attributes, metadata, target features, or sanitizer hooks implied by the file name and directives.
- FileCheck surface includes 35 check/comment assertion line(s), covering: `symbol labels`, `signature continuations`, `call instruction shape`, `return instruction shape`.

## Risks
- Target-specific expectations can fail when LLVM changes ABI spelling, object format directives, or default target features.

## Test/Build Signals
- Source size: 147 line(s).
- Test directives: 3 `//@` directive line(s).
- Compile flags observed:
- `//@ compile-flags: --target s390x-unknown-linux-gnu -Copt-level=3`
- Availability gates observed:
- `//@ needs-llvm-components: systemz`
- FileCheck/assertion comments: 35 relevant line(s); these are the primary regression signal for this codegen test.
- No runtime execution signal is expected unless the directives say otherwise; success is normally compile plus exact IR/assembly matching.
