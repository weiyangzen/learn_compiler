# Research: sources/rust/compiler/rustc_public_bridge/src/bridge.rs

## Purpose

`bridge.rs` declares the traits that abstract stable `rustc_public` component construction from the rustc-side bridge.

## Important APIs and Data Structures

- `Error` constructs bridge errors from strings or internal debug values.
- `Prov<B>` constructs stable provenance values from bridge allocation IDs.
- `Allocation<B>` constructs stable allocation values from bytes, pointer provenance, alignment, mutability, bridge tables, and compiler context.
- `make_bridge_trait!` defines newtype-construction traits for crate items, defs, functions, closures, coroutines, aliases, params, traits, impls, regions, associated items, opaque defs, and statics.

## Control Flow

The file defines trait interfaces and a macro that expands many identical `fn new(did: B::DefId) -> Self` traits. Implementations are supplied by the concrete bridge type outside this file.

## Dependencies

The file depends on `std::fmt::Debug`, `CompilerCtxt`, `Tables`, `Bridge`, and rustc MIR mutability/allocation ID types.

## Integration Points

`rustc_public_bridge::Bridge` in `lib.rs` uses these traits as associated type bounds. Conversion code uses `Tables` methods to call these constructors and produce stable wrapper values.

## Risks

The traits assume stable wrappers are simple constructors over bridge IDs. If a wrapper needs additional validation or data, the bridge abstraction must expand. Allocation construction is broader because it must carry byte/provenance data and can depend on table/context state.

## Test and Build Signals

Build verifies all bridge associated types implement these traits. Runtime conversion tests for defs, allocations, and provenance exercise the constructors indirectly.
