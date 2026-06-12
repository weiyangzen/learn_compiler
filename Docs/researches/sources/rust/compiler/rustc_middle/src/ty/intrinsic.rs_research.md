# Research: sources/rust/compiler/rustc_middle/src/ty/intrinsic.rs

## Purpose

`intrinsic.rs` stores the small type-system representation of compiler intrinsics and provides a convenience predicate for checking whether a definition is a specific intrinsic.

## Important APIs and Data Structures

- `IntrinsicDef` stores an intrinsic `name`, whether it `must_be_overridden` by backends, and whether it is `const_stable`.
- `TyCtxt::is_intrinsic(def_id, name)` queries `tcx.intrinsic(def_id)` and compares the registered symbol name.

## Control Flow

The control flow is intentionally minimal. `is_intrinsic` asks the intrinsic query for a `DefId`; if no intrinsic metadata exists it returns `false`, otherwise it compares the stored `Symbol` with the requested name.

## Dependencies

The file depends on derive macros for encoding, decoding, and stable hashing, `rustc_span::Symbol`, `DefId`, and `TyCtxt`'s intrinsic query.

## Integration Points

`IntrinsicDef` is re-exported from `ty::mod.rs`, so query providers and downstream compiler passes can use a stable metadata shape for intrinsic definitions. `TyCtxt::is_intrinsic` provides a lightweight check for code paths that care about a named intrinsic without manually handling the optional query result.

## Risks

The structure is small, but incorrect `must_be_overridden` or `const_stable` metadata can affect backend lowering or stable const evaluation. Name comparison depends on interned symbols being the authoritative intrinsic identity; callers should not assume a non-intrinsic item with a matching textual name is equivalent.

## Test and Build Signals

Build signals include successful encoding/decoding and query use across crate metadata. Behavioral signals include intrinsic lookup tests, const-stability checks for stable const fn contexts, and backend tests that require intrinsics marked `must_be_overridden` to be lowered outside normal MIR bodies.
