# Research: sources/rust/library/compiler-builtins/libm/src/libm_helper.rs

## Purpose

Provides a generic `Libm<T>` wrapper with associated functions that forward to the correct concrete `libm` routine for `f16`, `f32`, `f64`, and `f128` where available.

## Important APIs/Data Structures

`Libm<T>(PhantomData<T>)` is the type-level dispatch wrapper. The `libm_helper!` macro emits inherent methods for each float type and function list. Generated methods are inline forwarding shims, for example `Libm::<f32>::acos(x)` calls `acosf(x)`, while `Libm::<f64>::acos(x)` calls `acos(x)`. The file includes sorted API-list markers.

## Control Flow

Macro invocations enumerate supported functions per type. For each `(fn name(args) -> returns; => concrete_fn)` entry, the macro emits a public method that simply passes its arguments to the concrete function and returns the result. f16/f128 blocks are cfg-gated by build-script reliability and feature flags.

## Dependencies

The file depends on crate-root re-exports via `use crate::*`, `core::marker::PhantomData`, and cfgs from `configure.rs`. Concrete functions are implemented in the `math` module and re-exported by `src/lib.rs`.

## Integration Points

This wrapper integrates with generic callers that want `Libm::<T>::sin` style dispatch instead of manually selecting suffixes. The verify markers are part of API-list maintenance checked by tests and update scripts.

## Risks

The method inventory must remain synchronized with actual concrete functions and API-list tooling. Some f64 helper entries expose f32 functions for newer min/max variants, so signature review is important when editing macro entries.

## Test/Build Signals

Compilation catches missing concrete functions or wrong signatures. API-list checks catch ordering or generated-list drift, and doc examples exercise basic forwarding behavior.
