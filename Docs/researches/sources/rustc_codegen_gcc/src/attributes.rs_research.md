# Research: sources/rustc_codegen_gcc/src/attributes.rs

## Purpose

`attributes.rs` translates Rust function attributes into libgccjit function attributes and GCC target-feature strings. It handles inline policy, cold/pure/const flags, per-function target features, and ARM instruction-set attributes.

## Important APIs/Data Structures

- `from_fn_attrs()` is the exported entry point used after declaring a function for a `ty::Instance`.
- Under `feature = "master"`, `recursively_inline()` scans optimized MIR calls to avoid applying strict `always_inline` to functions that might call other always-inline functions.
- `inline_attr()` maps `InlineAttr` to `FnAttribute::{Inline, AlwaysInline, NoInline}` with an AMDGPU exception for `NoInline`.
- `to_gcc_features()` from `gcc_util.rs` maps Rust target feature names to GCC spellings before building a comma-separated `target` attribute payload.

## Control Flow

`from_fn_attrs()` fetches codegen attributes for an instance, derives the effective inline policy, applies libgccjit attributes when built against the master GCC API, then collects function-specific target features. It also appends global backend features so LTO and per-function codegen see a complete feature set. Feature strings are normalized by dropping unsupported `soft-float`, converting `+foo` to `foo`, and converting `-foo` to `no-foo`. GCC `target` attributes are only emitted for x86, x86_64, and PowerPC.

## Dependencies

This file depends on rustc HIR attributes, MIR terminators for recursive-inline detection, middle-layer codegen attributes, target architecture information, libgccjit `FnAttribute`, `CodegenCx`, and the feature-name translation in `gcc_util.rs`.

## Integration Points

`callee.rs` calls `attributes::from_fn_attrs()` after `CodegenCx::declare_fn()` creates a referenced function. Locally codegenerated mono items also depend on these attributes through the normal predefine/define path. The target-feature output must stay aligned with `gcc_util::new_context()` global options and rustc target-feature validation.

## Risks

Much of the attribute emission is gated behind `feature = "master"`, so non-master builds silently skip inline/cold/pure/const attributes. Recursive-inline detection is conservative and only checks direct MIR call terminators. Unsupported target attributes on non-listed architectures are ignored. The `-feature` conversion currently formats as `no-feature`, which preserves existing behavior but is sensitive to GCC attribute syntax.

## Test/Build Signals

Useful signals include building with and without `feature = "master"`, compiling functions marked `#[inline(always)]`, `#[inline(never)]`, `#[cold]`, `extern "C"` pure/const declarations, and target-feature-heavy x86/AArch64 code. LTO builds should be checked for retained global feature behavior.
