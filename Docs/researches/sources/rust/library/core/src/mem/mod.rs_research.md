# Research: sources/rust/library/core/src/mem/mod.rs

## Purpose

This file is the public `core::mem` module. It re-exports memory wrapper types and exposes core functions for forgetting, measuring layout, constructing unsafe values, moving values, transmuting bits, inspecting enum discriminants, computing offsets, and conjuring inhabited zero-sized values.

## Important APIs/Data Structures

- Re-exports/modules: `Alignment`, `ManuallyDrop`, `MaybeUninit`, `MaybeDangling`, `Assume`, `TransmuteFrom`, `DropGuard`, intrinsic `transmute`, and `type_info`.
- Destructor/layout functions: `forget`, `forget_unsized`, `size_of`, `size_of_val`, unsafe `size_of_val_raw`, deprecated `min_align_of` and `min_align_of_val`, `align_of`, `align_of_val`, unsafe `align_of_val_raw`, and `needs_drop`.
- Unsafe constructors: unsafe `zeroed`, deprecated unsafe `uninitialized`, unsafe `transmute_copy`, `transmute_prefix`, `transmute_neo`, and unsafe `conjure_zst`.
- Move utilities: `swap`, `take`, `replace`, `drop`, and unstable `copy`.
- Enum utilities: `Discriminant<T>`, `discriminant`, and unstable `variant_count`.
- Internal/public unstable `SizedTypeProperties` gives associated constants `SIZE`, `ALIGN`, `ALIGNMENT`, `IS_ZST`, `LAYOUT`, and `MAX_SLICE_LEN`.
- Macro `offset_of!` delegates to builtin offset calculation.

## Control Flow

Many functions are thin wrappers around intrinsics or pointer primitives. `forget` wraps in `ManuallyDrop`; `forget_unsized` calls `intrinsics::forget`. `size_of`/`align_of` read `SizedTypeProperties`, while dynamic versions call raw layout intrinsics. `zeroed` creates a zeroed `MaybeUninit` and assumes init; `uninitialized` uses `MaybeUninit::uninit().assume_init()` with deprecation warnings. `swap` uses a temporary and nonoverlapping pointer copies. `replace` reads the old destination and writes the new source. `take` delegates to `replace(Default::default())`. `drop` relies on taking ownership and then normal drop glue at function end. Transmute helpers use intrinsic unchecked transmutes, unions, and compile-time size comparisons/assertions.

## Dependencies

The module depends on `Layout`, `TrivialClone`, `Ordering`, `Destruct`, `DiscriminantKind`, `const_assert`, `clone`, `cmp`, `fmt`, `hash`, `intrinsics`, and `ptr`. It owns sibling modules `alignment`, `manually_drop`, `maybe_uninit`, `maybe_dangling`, `transmutability`, and `drop_guard`.

## Integration Points

This is one of the central `core` modules and is used by collections, pointer APIs, pinning patterns, FFI, const evaluation, enum matching tools, and unsafe-code abstractions. `Discriminant<T>` relies on `marker::DiscriminantKind`. `SizedTypeProperties` feeds `Alignment` and many internal ZST/layout checks. `offset_of!` integrates with compiler builtin syntax. `type_info` exposes experimental reflection-like metadata through `TypeId`.

## Risks

Most APIs have soundness-critical contracts. Raw DST layout functions require valid metadata and no size overflow. `zeroed`, `uninitialized`, `transmute_copy`, `transmute_prefix`, `transmute_neo`, and `conjure_zst` can create invalid values if caller obligations are wrong. `swap`/`replace` must avoid double-drop and preserve aliasing rules. `Discriminant<T>` must remain opaque; transmuting it to a primitive is UB. `SizedTypeProperties` constants must match rustc layout exactly.

## Test/Build Signals

Signals include libcore and libstd tests for all `mem` APIs, Miri tests for unsafe preconditions, const-eval tests for const-stable functions, UI tests for deprecations and feature gates, layout tests across targets, `offset_of!` macro tests including DST and enum feature gates, and compiler bootstrap because lang items and intrinsics are wired through rustc.
