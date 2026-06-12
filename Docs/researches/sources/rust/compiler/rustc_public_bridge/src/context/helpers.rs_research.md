# Research: sources/rust/compiler/rustc_public_bridge/src/context/helpers.rs

## Purpose

`context/helpers.rs` declares helper traits that abstract selected rustc context operations behind a stable bridge-facing API.

## Important APIs and Data Structures

- `TyHelpers::new_foreign` constructs a rustc foreign type from a `DefId`.
- `TypingEnvHelpers::fully_monomorphized` returns a fully monomorphized typing environment.
- `AllocRangeHelpers::alloc_range` constructs an interpreter allocation range from offset and size.

## Control Flow

This file declares trait signatures only. Implementations in `context/impls.rs` delegate to rustc APIs.

## Dependencies

The file depends on `rustc_middle::ty`, `rustc_middle::ty::Ty`, `rustc_middle::mir::interpret::AllocRange`, `rustc_abi::Size`, and `rustc_span::def_id::DefId`.

## Integration Points

Bridge allocation and conversion code imports these helpers instead of directly calling rustc functions, reducing the number of direct API touchpoints.

## Risks

The abstraction is intentionally thin. Rustc API changes for foreign type construction, typing environments, or allocation ranges still require updates to these traits and impls.

## Test and Build Signals

Build verifies signatures match rustc internals. Allocation filtering, layout queries, and foreign type creation exercise these helpers indirectly.
