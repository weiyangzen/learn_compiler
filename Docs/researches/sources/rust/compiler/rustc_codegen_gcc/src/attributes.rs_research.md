# Research: sources/rust/compiler/rustc_codegen_gcc/src/attributes.rs

## Purpose

`attributes.rs` applies Rust codegen attributes to libgccjit functions, including inline hints, cold/pure/const attributes, target features, and instruction-set attributes.

## Important APIs and Data Structures

- `from_fn_attrs()` is the public entry point for applying attributes to a GCC function.
- `recursively_inline()` detects functions that may call another always-inline function.
- `inline_attr()` maps rustc `InlineAttr` values to GCC `FnAttribute` values.
- `to_gcc_features()` converts Rust target feature names to GCC-compatible feature names.

## Control Flow

`from_fn_attrs()` obtains codegen attributes for an instance. With the `master` feature, it determines the effective inline attribute, avoids `always_inline` for potentially recursive inline chains, and applies cold/pure/const attributes. It then combines per-function target features, instruction-set flags, and global backend features, filters or rewrites feature strings, and applies GCC's `target` attribute on architectures where this backend supports it.

## Dependencies

The file depends on `gccjit::Function`, rustc codegen attributes, MIR terminators, target architecture metadata, `CodegenCx`, and GCC feature conversion utilities. Many function attributes are gated by `feature = "master"`.

## Integration Points

Function declaration/lowering code calls `from_fn_attrs()` after creating GCC functions. Its output affects optimization, inlining, target-feature-specific codegen, and FFI function metadata.

## Risks

GCC treats `always_inline` as a hard requirement, so applying it to recursive inline chains can fail compilation; this file mitigates that with MIR scanning. Target feature handling is only enabled for selected architectures and ignores soft-float. Attribute behavior diverges between master and non-master feature builds.

## Test and Build Signals

Signals include successful compilation of functions with `#[inline]`, `#[cold]`, target features, instruction-set attrs, and SIMD examples in `std_example.rs`. Regressions may appear as GCC inline errors, missing target-feature codegen, or changed optimization behavior.
