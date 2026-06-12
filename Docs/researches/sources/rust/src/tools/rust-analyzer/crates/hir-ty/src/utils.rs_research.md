# Research: sources/rust/src/tools/rust-analyzer/crates/hir-ty/src/utils.rs

## Purpose

This file collects small `hir-ty` utilities that require database access but are not large enough to be separate query modules. It covers equality-preserving unsafe updates, Fn trait iteration, supertrait lookup, call unsafety classification, enum variant detection from bytes, and an iterator adapter for adjusted enumeration.

## Important APIs and Data Structures

- `unsafe_update_eq<T>` updates a pointed-to value only when `PartialEq` reports it changed and returns whether an update occurred.
- `fn_traits` returns available `Fn`, `FnMut`, and `FnOnce` lang item trait ids.
- `direct_super_traits` and `all_super_traits` expose `SupertraitsInfo` query results.
- `Unsafety` classifies a call as `Safe`, `Unsafe`, or `DeprecatedSafe2024`.
- `TargetFeatureIsSafeInTarget` records whether target-feature calls are safe for the target family.
- `target_feature_is_safe_in_target` treats wasm targets as target-feature-safe and other targets as unsafe.
- `is_fn_unsafe_to_call` determines whether a function call requires unsafe context.
- `detect_variant_from_bytes` maps enum object bytes to an enum variant and variant layout using direct or niche tag encoding.
- `EnumerateAndAdjust` and `EnumerateAndAdjustIterator` enumerate an iterator while skipping an omitted index gap.

## Control Flow

`is_fn_unsafe_to_call` reads a `FunctionSignature`, then checks explicit `unsafe`, target-feature safety and caller feature superset, `deprecated_safe_2024` edition behavior, and finally extern-block containment where functions are unsafe unless marked safe.

`detect_variant_from_bytes` switches on enum layout variant representation. Single-variant enums return the known variant. Multiple-variant layouts read the tag bytes at the tag field offset, pad to 16 bytes, and either match direct discriminants through `const_eval_discriminant` or compute a niche candidate by subtracting `niche_start` and mapping non-untagged variants.

`EnumerateAndAdjustIterator::enumerate_and_adjust` computes a gap length from expected and actual lengths, then `Iterator::next` returns normal indices before the gap and offset indices after the gap.

## Dependencies

The file uses target metadata from `base_db::target`, definition ids and signatures from `hir_def`, target layouts from `rustc_abi`, editions from `span`, and `HirDatabase`. Layout-related helpers come from `crate::layout::{Layout, TagEncoding}` and `crate::mir::pad16`; supertrait data comes from `crate::lower::SupertraitsInfo`; function target-feature checks use `crate::TargetFeatures`.

## Integration Points

- Call expression diagnostics and unsafe checking can use `is_fn_unsafe_to_call` for function-call safety classification.
- Trait and method code can use `fn_traits`, `direct_super_traits`, and `all_super_traits` without depending directly on lower-level query details.
- MIR evaluation and layout interpretation can use `detect_variant_from_bytes` when decoding enum values.
- Incremental or salsa-adjacent storage code can use `unsafe_update_eq` to avoid replacing equal values and triggering unnecessary downstream work.
- Lowering code that has elided fields or gaps can use `enumerate_and_adjust` to preserve expected indices.

## Risks

- `unsafe_update_eq` relies on a valid unique mutable pointer and a meaningful `PartialEq`; a buggy equality implementation can suppress an update by design.
- Target-feature unsafety depends on target architecture and caller feature implication handling; wasm is treated specially.
- Edition-specific deprecated-safe behavior must stay aligned with Rust 2024 semantics.
- `detect_variant_from_bytes` assumes tag field layout and byte slice length are valid; incorrect layout or insufficient bytes can panic through slicing.
- Niche variant mapping depends on layout variant ordering and must remain consistent with `rustc_abi` representation.
- `enumerate_and_adjust` assumes `expected_len >= actual_len`; otherwise gap length underflows.

## Test/Build Signals

There are no in-file tests. Build success validates API compatibility with target data, signatures, layouts, and supertrait queries. Behavioral coverage should come from unsafe-call diagnostics, target-feature tests, extern-block call tests, layout/MIR eval tests for enum discriminants and niche encoding, supertrait method-resolution tests, and users of adjusted enumeration. For `unsafe_update_eq`, useful tests would verify both changed and equal values, including that equal values are not overwritten.
