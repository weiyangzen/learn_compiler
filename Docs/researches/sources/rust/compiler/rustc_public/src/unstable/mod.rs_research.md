# Research: sources/rust/compiler/rustc_public/src/unstable/mod.rs

## Purpose

`unstable/mod.rs` collects all `rustc_public` code that directly depends on rustc internals and declares the unstable conversion traits used at that boundary.

## Important APIs and Data Structures

- `InternalCx<'tcx>` abstracts selected safe-to-call rustc internals for reverse conversion.
- `Stable<'tcx>` converts rustc internal values into stable `rustc_public` IR.
- `RustcInternal` converts selected stable IR values back into rustc internal values.
- `new_item_kind` maps eligible rustc `DefKind` values into stable `ItemKind`.
- Submodules: `convert` and `internal_cx`.

## Control Flow

Conversion traits receive bridge tables and compiler context so they can preserve stable identity while translating. `new_item_kind` pattern-matches rustc definition kinds, accepts callable/const/static/constructor kinds, and treats unsupported item categories as unreachable.

## Dependencies

The module depends on `rustc_hir`, `rustc_middle::{mir, ty}`, `TyCtxt`, rustc list types, bridge `Tables`, `CompilerCtxt`, `BridgeTys`, and stable `ItemKind`/`CtorKind`.

## Integration Points

All stable and reverse conversion modules are rooted here. The public compiler interface and bridge context use these traits to expose rustc internals through stable handles while keeping direct rustc access under the unstable namespace.

## Risks

The traits intentionally have no stability guarantees. `new_item_kind` will panic for many `DefKind` variants if called in the wrong context. Rustc API drift can affect every method in `InternalCx` and every conversion impl.

## Test and Build Signals

Signals include successful compilation against current rustc internals, conversion tests in both directions, and item discovery tests that ensure only supported definition kinds are passed to `new_item_kind`.
