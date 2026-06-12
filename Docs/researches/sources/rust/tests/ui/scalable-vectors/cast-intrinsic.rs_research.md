# Research: sources/rust/tests/ui/scalable-vectors/cast-intrinsic.rs
## Purpose
This listed file exercises scalable SIMD vector type checking and codegen restrictions for `cast-intrinsic`. In compiletest terms, it is expected to type-check/compile without diagnostics.

## Important APIs/Data Structures
- struct `svbool_t`
- struct `svbool2_t`
- struct `svint64_t`
- struct `nxv2i16`
- trait `SveInto`
- impl block
- fn `svld1sh_gather_s64offset_s64`
- Attributes present: `#![crate_type = "lib"]`, `#![allow(incomplete_features, internal_features, improper_ctypes)]`, `#![feature(abi_unadjusted, core_intrinsics, link_llvm_intrinsics, rustc_attrs)]`, `#[derive(Copy, Clone)]`, `#[rustc_scalable_vector(16)]`, `#[allow(non_camel_case_types)]`, `#[rustc_scalable_vector(2)]`, `#[target_feature(enable = "sve")]`.

## Control Flow
- Extern declarations or FFI attributes are parsed/type-checked as part of the compile-time path.

## Dependencies
- Imports: `std::intrinsics::simd::simd_cast`.

## Integration Points
- Target filters and needs directives constrain where the harness should run this test.

## Risks
- Scalable vector validation is tied to target architecture support and LLVM scalable-vector restrictions.

## Test/Build Signals
- Compiletest directives observed: `check-pass`, `only-aarch64`.
- Inline diagnostic expectation markers: 0.
- Crate/item attributes influencing the build: `#![crate_type = "lib"]`, `#![allow(incomplete_features, internal_features, improper_ctypes)]`, `#![feature(abi_unadjusted, core_intrinsics, link_llvm_intrinsics, rustc_attrs)]`, `#[derive(Copy, Clone)]`, `#[rustc_scalable_vector(16)]`, `#[allow(non_camel_case_types)]`, `#[rustc_scalable_vector(2)]`, `#[target_feature(enable = "sve")]`.
- Platform/configuration tokens seen in source: `aarch64`, `cfg_attr( target_arch = "aarch64", link_name = concat!("llvm.aarch64.sve.convert.from.svbool.nxv2i1")`, `cfg_attr( target_arch = "aarch64", link_name = "llvm.aarch64.sve.ld1.gather.nxv2i16" )`, `target_feature`.
- Source size: 65 line(s), 1746 byte(s), from the listed file only.
