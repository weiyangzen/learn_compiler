# Research: sources/rust/compiler/rustc_public/src/lib.rs

## Purpose
This is the crate root for the unstable `rustc_public` API. It declares modules, exports core handles and errors, defines crate/item metadata APIs, and implements bridge-facing handle constructors and allocation conversion glue.

## Important APIs/data structures
Public items include `Symbol`, `CrateNum`, `Crate`, `CrateItem`, `ItemKind`, `CtorKind`, `Filename`, `CrateItems`, `TraitDecls`, `ImplTraitDecls`, `AssocItems`, `Opaque`, and top-level query functions such as `entry_fn`, `local_crate`, `find_crates`, `external_crates`, `all_local_items`, `all_trait_decls`, and `all_trait_impls`. The `bridge_impl!` macro implements bridge constructor traits for many typed handles. `ThreadLocalIndex` marks handles as tied to the current run.

## Control flow
Public methods call `compiler_interface::with` and delegate to `CompilerInterface`. `CrateItem::emit_mir` checks for a body and pretty-prints it. Bridge impls construct stable newtypes from `DefId`s, and allocation bridge impls convert byte/provenance/mutability data into stable `Allocation`.

## Dependencies
The crate root depends on `rustc_public_bridge`, `serde`, standard formatting/IO, the compiler interface, MIR, type, ABI, target, error, and crate definition modules. `rustc_internal` is conditionally exported behind the feature of the same name.

## Integration points
This is the primary import surface for users. It reexports `CrateDef`, `DefId`, error types, MIR modules, ABI, target, type APIs, and visitor APIs. Bridge constructor implementations connect rustc internals to public handles.

## Risks
The API is explicitly unstable. `Opaque` debug strings are useful but not semantic. `ThreadLocalIndex` prevents `Send`/`Sync` but cannot fully prevent using handles from the wrong `run` invocation. `CrateItem::expect_body` can panic if no body exists.

## Test/build signals
Unit serialization tests verify index wrappers. Broader integration tests should call top-level crate/item queries, body retrieval, MIR emission, bridge conversions, and feature-gated `rustc_internal` exports.
