# Research: sources/rust/tests/ui/scalable-vectors/closure-capture.rs
## Purpose
This listed file exercises scalable SIMD vector type checking and codegen restrictions for `closure-capture`. In compiletest terms, it anchors one or more compiler diagnostics.

## Important APIs/Data Structures
- struct `svint32_t`
- fn `svdup_n_s32`
- fn `svxar_n_s32`
- fn `run`
- fn `foo`
- Attributes present: `#![allow(incomplete_features, internal_features)]`, `#[derive(Copy, Clone)]`, `#[rustc_scalable_vector(4)]`, `#[allow(non_camel_case_types)]`, `#[inline(never)]`, `#[target_feature(enable = "sve")]`, `#[cfg_attr(target_arch = "aarch64", link_name = "llvm.aarch64.sve.dup.x.nxv4i32")]`, `#[inline]`, `#[target_feature(enable = "sve,sve2")]`, `#[cfg_attr(target_arch = "aarch64", link_name = "llvm.aarch64.sve.xar.nxv4i32")]`.

## Control Flow
- Extern declarations or FFI attributes are parsed/type-checked as part of the compile-time path.

## Dependencies
- No explicit imports or extern crates are visible; dependencies are primarily the language prelude, compiletest harness, and rustc diagnostics.

## Integration Points
- Compiler flags or environment directives are part of the contract: `compile-flags: --crate-type=lib`.
- Target filters and needs directives constrain where the harness should run this test.

## Risks
- Scalable vector validation is tied to target architecture support and LLVM scalable-vector restrictions.
- Inline `//~` expectations make wording/span changes visible even when the semantic behavior is unchanged.

## Test/Build Signals
- Compiletest directives observed: `compile-flags: --crate-type=lib`, `only-aarch64`.
- Inline diagnostic expectation markers: 1.
- Crate/item attributes influencing the build: `#![allow(incomplete_features, internal_features)]`, `#[derive(Copy, Clone)]`, `#[rustc_scalable_vector(4)]`, `#[allow(non_camel_case_types)]`, `#[inline(never)]`, `#[target_feature(enable = "sve")]`, `#[cfg_attr(target_arch = "aarch64", link_name = "llvm.aarch64.sve.dup.x.nxv4i32")]`, `#[inline]`, `#[target_feature(enable = "sve,sve2")]`, `#[cfg_attr(target_arch = "aarch64", link_name = "llvm.aarch64.sve.xar.nxv4i32")]`.
- Platform/configuration tokens seen in source: `aarch64`, `cfg_attr(target_arch = "aarch64", link_name = "llvm.aarch64.sve.dup.x.nxv4i32")`, `cfg_attr(target_arch = "aarch64", link_name = "llvm.aarch64.sve.xar.nxv4i32")`, `target_feature`.
- Source size: 51 line(s), 1285 byte(s), from the listed file only.
