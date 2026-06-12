# Research: sources/rust/tests/ui/scalable-vectors/select-intrinsic.rs
## Purpose
This listed file exercises scalable SIMD vector type checking and codegen restrictions for `select-intrinsic`. In compiletest terms, it is expected to type-check/compile without diagnostics.

## Important APIs/Data Structures
- struct `svbool_t`
- struct `svint8_t`
- fn `svsel_s8`
- Attributes present: `#![crate_type = "lib"]`, `#![allow(incomplete_features, internal_features, improper_ctypes)]`, `#![feature(abi_unadjusted, core_intrinsics, link_llvm_intrinsics, rustc_attrs)]`, `#[derive(Copy, Clone)]`, `#[rustc_scalable_vector(16)]`, `#[allow(non_camel_case_types)]`, `#[target_feature(enable = "sve")]`.

## Control Flow
- The file is mostly declarative: rustc parses the listed items, resolves names/types, and compares diagnostics against annotations.

## Dependencies
- Imports: `std::intrinsics::simd::simd_select`.

## Integration Points
- Target filters and needs directives constrain where the harness should run this test.

## Risks
- Scalable vector validation is tied to target architecture support and LLVM scalable-vector restrictions.

## Test/Build Signals
- Compiletest directives observed: `check-pass`, `only-aarch64`.
- Inline diagnostic expectation markers: 0.
- Crate/item attributes influencing the build: `#![crate_type = "lib"]`, `#![allow(incomplete_features, internal_features, improper_ctypes)]`, `#![feature(abi_unadjusted, core_intrinsics, link_llvm_intrinsics, rustc_attrs)]`, `#[derive(Copy, Clone)]`, `#[rustc_scalable_vector(16)]`, `#[allow(non_camel_case_types)]`, `#[target_feature(enable = "sve")]`.
- Platform/configuration tokens seen in source: `aarch64`, `target_feature`.
- Source size: 22 line(s), 630 byte(s), from the listed file only.
