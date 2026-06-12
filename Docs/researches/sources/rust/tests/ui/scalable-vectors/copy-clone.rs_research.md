# Research: sources/rust/tests/ui/scalable-vectors/copy-clone.rs
## Purpose
This listed file exercises scalable SIMD vector type checking and codegen restrictions for `copy-clone`. In compiletest terms, it anchors one or more compiler diagnostics.

## Important APIs/Data Structures
- struct `svint32_t`
- fn `svdup_n_s32`
- fn `require_copy`
- fn `test`
- fn `main`
- Attributes present: `#![feature(simd_ffi, rustc_attrs, link_llvm_intrinsics)]`, `#[derive(Copy, Clone)]`, `#[rustc_scalable_vector(4)]`, `#[allow(non_camel_case_types)]`, `#[target_feature(enable = "sve")]`, `#[cfg_attr(target_arch = "aarch64", link_name = "llvm.aarch64.sve.dup.x.nxv4i32")]`.

## Control Flow
- Execution enters `main`, which is the primary runtime or diagnostic trigger for this UI test.
- Extern declarations or FFI attributes are parsed/type-checked as part of the compile-time path.

## Dependencies
- No explicit imports or extern crates are visible; dependencies are primarily the language prelude, compiletest harness, and rustc diagnostics.

## Integration Points
- Target filters and needs directives constrain where the harness should run this test.

## Risks
- Scalable vector validation is tied to target architecture support and LLVM scalable-vector restrictions.
- Inline `//~` expectations make wording/span changes visible even when the semantic behavior is unchanged.

## Test/Build Signals
- Compiletest directives observed: `build-pass`, `only-aarch64`.
- Inline diagnostic expectation markers: 1.
- Crate/item attributes influencing the build: `#![feature(simd_ffi, rustc_attrs, link_llvm_intrinsics)]`, `#[derive(Copy, Clone)]`, `#[rustc_scalable_vector(4)]`, `#[allow(non_camel_case_types)]`, `#[target_feature(enable = "sve")]`, `#[cfg_attr(target_arch = "aarch64", link_name = "llvm.aarch64.sve.dup.x.nxv4i32")]`.
- Platform/configuration tokens seen in source: `aarch64`, `cfg_attr(target_arch = "aarch64", link_name = "llvm.aarch64.sve.dup.x.nxv4i32")`, `target_feature`.
- Source size: 31 line(s), 758 byte(s), from the listed file only.
