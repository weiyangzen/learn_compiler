# Research: sources/rust/compiler/rustc_public_bridge/src/context/mod.rs

## Purpose

`context/mod.rs` defines `CompilerCtxt`, the bridge object that gives `rustc_public` controlled access to rustc's `TyCtxt` and implements rustc layout/ABI helper traits.

## Important APIs and Data Structures

- `CompilerCtxt<'tcx, B>` stores `TyCtxt<'tcx>` plus a `PhantomData<B>`.
- `CompilerCtxt::new` creates a context from `TyCtxt`.
- Implements `FnAbiOfHelpers`, `LayoutOfHelpers`, `HasTypingEnv`, `HasTyCtxt`, and `HasDataLayout`.
- Reexports helper traits from `helpers`.

## Control Flow

The context constructor stores `tcx`. Layout and function ABI helper impls convert rustc layout/ABI errors into `B::Error` messages. Typing environment methods always return `TypingEnv::fully_monomorphized()`, and trait impls expose `tcx` and target data layout to rustc helper code.

## Dependencies

The module depends on `rustc_abi::HasDataLayout`, rustc layout helper traits, `rustc_middle::ty::{Ty, TyCtxt}`, `PhantomData`, bridge `Bridge`, and bridge `Error`.

## Integration Points

Every stable conversion takes a `CompilerCtxt`. Allocation helpers, layout queries, function ABI queries, and context impl methods all use this wrapper to mediate rustc access.

## Risks

The context hardcodes fully monomorphized typing for layout/ABI helpers. Error formatting is user-facing through stable errors, so changes may affect diagnostics. The wrapper exposes raw `tcx` publicly within the crate, so internal modules can still be tightly coupled to rustc.

## Test and Build Signals

Signals include successful layout and ABI queries, correct conversion of rustc errors into bridge errors, access to target data layout, and compilation of modules that require rustc `HasTyCtxt`/`HasTypingEnv` traits.
