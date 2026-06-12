# Research: sources/rust/tests/auxiliary/minicore.rs

## Purpose

`sources/rust/tests/auxiliary/minicore.rs` is a auxiliary support source used by compiler tests. Auxiliary `minicore` prelude which stubs out `core` items for `no_core` tests that need to work in cross-compilation scenarios where no `core` is available (that don't want nor need to `-Zbuild-std`). # Important notes - `minicore` is **only** intended for `core` items, and the stubs should match the actual `core` items. For identical error output, any `diagnostic` attributes (e.g. `on_unimplemented`) should also be replicated here. - Be careful of adding new features and things that are only available for a.

## Important APIs/Data Structures

Functions/entry points: `uninit`, `new`, `add`, `neg`, `drop_glue`, `call_once`, `call_mut`, `call`, `drop`, `copy_nonoverlapping`, `transmute`, `size_of`, `align_of`, `write_volatile`, `volatile_store`. Types/data structures: `struct PhantomData`, `struct ManuallyDrop`, `struct NonNull`, `struct NonZero`, `struct Unique`, `struct UnsafeCell`, `enum Option`, `enum Result`, `enum c_void`, `enum Ordering`, `enum SimdAlign`, `union MaybeUninit`, `trait PointeeSized`, `trait MetaSized`, `trait Sized`, `trait Destruct`, `trait LegacyReceiver`, `trait Copy`, and 19 more. Constants/statics: `T`, `N`, `fn`, `unsafe`, `parameter`. Crate attributes/features: `feature(
    no_core,
    intrinsics,
    lang_items,
    auto_traits,
    freeze_impls,
    negative_impls,
    pattern_types,
    rustc_attrs,
    decl_macro,
    f16,
    f128,
    transparent_unions,
    asm_experimental_arch,
    unboxed_closures
)`, `allow(unused, improper_ctypes_definitions, internal_features)`, `no_std`, `no_core`.

## Control Flow

Compiletest asks rustc to compile the crate, then FileCheck scans the emitted output. Within the source, the main callable anchors are `uninit`, `new`, `add`, `neg`, `drop_glue`, `call_once`, `call_mut`, `call`, `drop`, `copy_nonoverlapping`, `transmute`, `size_of`, `align_of`, `write_volatile`, and 1 more; most bodies are intentionally small so backend ABI, attribute, or instruction choices dominate the output.

## Dependencies

Dependencies are Rust compiler test harness, rustc codegen, and LLVM/FileCheck output matching.

## Integration Points

It integrates with the Rust compiletest suite as a support-library compilation case. The symbols `uninit`, `new`, `add`, `neg`, `drop_glue`, `call_once` provide stable anchors for FileCheck, ABI lowering, optimizer, backend, or dependent-test behavior.

## Risks

Key risks: unsafe, FFI, or assembly snippets may encode ABI details that are easy to weaken accidentally.

## Test/Build Signals

No explicit compiletest directives are embedded in the file; it relies on the surrounding test suite defaults. There are no direct FileCheck expectations in this source; success is primarily compile/build completion or use by dependent tests. Expected signal is successful compilation as an auxiliary crate/object and correct behavior when linked into dependent tests.
